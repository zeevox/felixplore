<script lang="ts">
  import type { Article } from "$lib/types/article";
  import dayjs from "dayjs";
  import advancedFormat from "dayjs/plugin/advancedFormat";
  dayjs.extend(advancedFormat);

  let { article }: { article: Article } = $props();

  const original = $derived(
    `https://issues.felixonline.co.uk/${article.publication}_${article.issue_no}.pdf#page=${article.page_no}`,
  );
</script>

<article>
  <header class="border-surface-950-50 space-y-3 border-b pb-4">
    {#if article.category}
      <p class="kicker">{article.category}</p>
    {/if}

    <h1 class="text-3xl leading-tight font-bold md:text-5xl">{article.headline}</h1>

    {#if article.strapline}
      <p class="text-lg md:text-xl">{article.strapline}</p>
    {/if}

    <p class="meta">
      {#if article.author}
        By <a class="font-bold" href={"/search?query=" + encodeURIComponent(article.author)}
          >{article.author}</a
        >
        <span class="mx-1" aria-hidden="true">·</span>
      {/if}
      <time datetime={dayjs(article.article_date).format("YYYY-MM-DD")}
        >{dayjs(article.article_date).format("Do MMMM YYYY")}</time
      >
      <span class="mx-1" aria-hidden="true">·</span>
      <a class="underline" href={original} target="_blank" rel="noopener noreferrer">
        <em class="capitalize">{article.publication}</em> #{article.issue_no}, page {article.page_no}
        (original scan) ↗
      </a>
    </p>
  </header>

  <div class="copy mt-6">
    {#each article.txt.split("\n\n") as paragraph, i (i)}
      <p>{paragraph}</p>
    {/each}
  </div>
</article>

<style>
  .copy {
    max-width: 34em;
    font-size: 1.0625rem;
    line-height: 1.55;
    hyphens: auto;
    text-wrap: pretty;
  }
  /* Narrow columns justify into rivers without a typesetter's hand; justify only at reading width. */
  @media (min-width: 40rem) {
    .copy {
      text-align: justify;
    }
  }
  .copy p + p {
    text-indent: 1.5em;
  }
</style>
