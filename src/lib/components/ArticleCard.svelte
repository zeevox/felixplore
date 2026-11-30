<script lang="ts">
  import type { Article } from "$lib/types/article";
  import dayjs from "dayjs";

  let { article }: { article: Article } = $props();

  function truncateText(text: string, maxLength: number = 160): string {
    if (text.length <= maxLength) {
      return text;
    }
    return text.substring(0, text.lastIndexOf(" ", maxLength)) + "…";
  }

  const displayText = $derived(article.strapline || truncateText(article.txt));
</script>

<a href={`/article/${article.id}`} class="group block py-4">
  {#if article.category}
    <p class="kicker mb-1">{article.category}</p>
  {/if}
  {#if article.headline}
    <h3 class="mb-1 text-xl leading-tight font-bold group-hover:underline">
      {article.headline}
    </h3>
  {/if}
  <p class="mb-2">{displayText}</p>
  <p class="meta">
    <span class="capitalize">{article.publication}</span> #{article.issue_no}
    <span class="mx-1" aria-hidden="true">·</span>
    {dayjs(article.article_date).format("MMM YYYY")}
  </p>
</a>
