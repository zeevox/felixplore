<script lang="ts">
  import { onMount, onDestroy } from "svelte";
  import { browser } from "$app/environment";
  import { enhance } from "$app/forms";
  import { goto } from "$app/navigation";
  import Search from "@lucide/svelte/icons/search";
  import LoaderCircle from "@lucide/svelte/icons/loader-circle";
  import AlertTriangle from "@lucide/svelte/icons/alert-triangle";
  import Masthead from "$lib/components/Masthead.svelte";

  import type { Chart as ChartType, ChartComponentLike } from "chart.js";

  let Chart: typeof ChartType;
  let registerables: readonly ChartComponentLike[] = [];

  onMount(async () => {
    if (!browser) return;
    const chartJs = await import("chart.js");
    Chart = chartJs.Chart;
    registerables = chartJs.registerables;
    Chart.register(...registerables);
  });

  let { data } = $props<{
    query: string | null;
    trendData: Promise<{ year: number; popularity: number }[]> | null;
    error: string | null;
  }>();

  let formQuery = $state(data.query ?? "");

  let chartCanvas = $state<HTMLCanvasElement>();
  let chartInstance: ChartType | null = null;

  function createChart(chartData: { year: number; popularity: number }[]) {
    if (!Chart) {
      return;
    }
    if (chartInstance) {
      chartInstance.destroy();
    }
    if (!chartCanvas) return;

    const labels = chartData.map((d) => d.year.toString());
    const popularities = chartData.map((d) => d.popularity);

    const body = getComputedStyle(document.body);
    const primaryColor = body.getPropertyValue("--color-primary-500").trim();
    Chart.defaults.font.family = body.fontFamily;
    Chart.defaults.color = body.color;

    chartInstance = new Chart(chartCanvas, {
      type: "bar",
      data: {
        labels: labels,
        datasets: [
          {
            label: "Prevalence",
            data: popularities,
            backgroundColor: primaryColor,
            borderColor: primaryColor,
            borderWidth: 1,
            hoverBackgroundColor: primaryColor,
          },
        ],
      },
      options: {
        responsive: true,
        maintainAspectRatio: false,
        onClick: (event, elements) => {
          if (elements.length > 0 && data.query) {
            const chartElement = elements[0];
            const index = chartElement.index;
            const year = labels[index];

            const searchParams = new URLSearchParams();
            searchParams.set("query", data.query);
            searchParams.set("startYear", year);
            searchParams.set("endYear", year);

            goto(`/search?${searchParams.toString()}`);
          }
        },
        scales: {
          y: {
            title: {
              display: true,
              text: "Prevalence",
            },
            beginAtZero: true,
            ticks: {
              callback: function (value) {
                const numValue = typeof value === "string" ? parseFloat(value) : value;
                return numValue.toFixed(3);
              },
            },
          },
          x: {
            title: {
              display: true,
              text: "Year",
            },
          },
        },
        plugins: {
          legend: {
            display: false,
          },
          tooltip: {
            mode: "index",
            intersect: false,
            callbacks: {
              label: function (context) {
                let label = context.dataset.label || "";
                if (label) {
                  label += ": ";
                }
                if (context.parsed.y !== null) {
                  label += context.parsed.y.toFixed(4);
                }
                return label;
              },
            },
          },
        },
      },
    });
  }

  $effect(() => {
    if (!data.trendData || !chartCanvas || !data.query) {
      if (chartInstance && chartCanvas) {
        chartInstance.destroy();
        chartInstance = null;
        const ctx = chartCanvas.getContext("2d");
        if (ctx) ctx.clearRect(0, 0, chartCanvas.width, chartCanvas.height);
      }
      return;
    }

    (async () => {
      const chartData = await data.trendData;
      if (chartData.length > 0) {
        createChart(chartData);
      } else if (chartInstance && chartCanvas) {
        chartInstance.destroy();
        chartInstance = null;
        const ctx = chartCanvas.getContext("2d");
        if (ctx) ctx.clearRect(0, 0, chartCanvas.width, chartCanvas.height);
      }
    })();
  });

  onDestroy(() => {
    if (chartInstance) {
      chartInstance.destroy();
    }
  });
</script>

<svelte:head>
  <title>Trend Analysis {data.query ? `- ${data.query}` : ""}</title>
  {#if data.query}
    <meta
      name="description"
      content={`Trend analysis for ${data.query} in the Felixplore archive.`}
    />
  {/if}
</svelte:head>

<Masthead>
  <form method="POST" use:enhance class="flex flex-1">
    <label for="query" class="sr-only">Analyse trend for a term</label>
    <input
      id="query"
      type="search"
      name="query"
      bind:value={formQuery}
      class="field flex-1"
      placeholder="Analyse trend for…"
    />
    <button type="submit" class="btn-ink">Analyse</button>
  </form>
</Masthead>

<main class="mx-auto max-w-6xl space-y-6 px-4 py-6 md:px-8">
  {#if data.query && !data.error}
    <header>
      <p class="kicker">Trend over time</p>
      <h1 class="text-3xl leading-tight font-bold md:text-4xl">{data.query}</h1>
      <p class="meta mt-1">Share of each year's articles about this. Click a bar to read them.</p>
    </header>
  {/if}

  {#if data.error}
    <div class="border-error-500 text-error-700-300 border p-4">
      <p class="font-bold">Error Analysing Trend</p>
      <p>{data.error}</p>
    </div>
  {:else if data.query}
    {#await data.trendData}
      <div class="meta flex flex-col items-center pt-16">
        <LoaderCircle size={40} class="mb-4 animate-spin" />
        <p class="text-lg">Loading trend data…</p>
      </div>
    {:then trendArray}
      {#if trendArray.length > 0}
        <div class="border-surface-950-50 border-t pt-4" style="height: 500px;">
          <canvas bind:this={chartCanvas}></canvas>
        </div>
      {:else}
        <div class="pt-12 text-center">
          <Search size={40} class="meta mx-auto mb-4" />
          <p class="text-lg">No trend data found for "<b>{data.query}</b>".</p>
          <p class="meta mt-1">
            This concept might not be prevalent enough in the archive, or the embedding model may
            not have found strong matches.
          </p>
        </div>
      {/if}
    {:catch err}
      <div class="border-error-500 text-error-700-300 border p-8 text-center">
        <AlertTriangle size={48} class="mx-auto mb-6 opacity-75" />
        <p class="mb-2 text-xl font-bold">Error Loading Trend Data</p>
        <p class="text-sm">
          {err.body?.message ||
            err.message ||
            "An unexpected error occurred while fetching trend data."}
        </p>
        <button class="btn-ink mt-6" onclick={() => window.location.reload()}>Try again</button>
      </div>
    {/await}
  {:else}
    <div class="meta flex flex-col items-center pt-16 text-center">
      <Search size={56} class="mb-4" />
      <p class="text-lg">Enter a term above to see how often the archive mentions it over time.</p>
    </div>
  {/if}
</main>
