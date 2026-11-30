<main class="mx-auto flex min-h-[85dvh] max-w-2xl flex-col justify-center px-4 py-12">
  <header class="text-center">
    <div class="rule-heavy"></div>
    <h1 class="nameplate py-4 text-6xl sm:text-8xl">Felixplore</h1>
    <div class="rule-heavy rotate-180"></div>
    <p class="meta mt-3">
      Search the archive of <em>Felix</em>, Imperial College's student newspaper since 1949.
    </p>
  </header>

  <form action="/search" method="GET" role="search" class="mt-10 flex">
    <label for="query" class="sr-only">Search the archive</label>
    <input
      id="query"
      type="search"
      name="query"
      class="field flex-1 text-lg"
      placeholder="Events, people, societies…"
    />
    <button type="submit" class="btn-ink">Search</button>
  </form>

  <nav class="mt-6 flex justify-center gap-8 text-sm font-bold tracking-wide uppercase">
    <a href="/random" class="hover:underline">I'm feeling lucky</a>
    <a href="/trends" class="hover:underline">Trends</a>
  </nav>
</main>
