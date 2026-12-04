<script>
  import { base } from "$app/paths";
  import featured from "$lib/data/featured.json";
  export let lang;
</script>

<section id="best-work" class="mb-16 scroll-mt-16 lg:scroll-mt-24" aria-label="Best work">
  <h2 class="mt-3 mb-10 text-xl font-medium tracking-tight text-orange-500 sm:text-3xl">
    {lang ? "Mes meilleurs projets" : "Best Work"}
  </h2>

  <ul class="grid gap-8 md:grid-cols-2">
    {#each featured as p}
      <li>
        <a
          href={p.link}
          class="group flex h-full flex-col overflow-hidden rounded-lg border border-slate-200/10 bg-slate-800/30 transition hover:border-orange-300/40 hover:bg-slate-800/60"
        >
          <img src="{base}{p.image}" alt={p.titre} class="h-56 w-full object-cover" />
          <div class="flex flex-1 flex-col p-5">
            <h3 class="text-lg font-medium text-yellow-700 sm:text-2xl">{p.titre}</h3>
            <div class="mt-1 text-sm font-medium text-gray-200">{lang ? p.role : p.roleeng}</div>
            <p class="mt-3 text-gray-300">{lang ? p.descriptionfr : p.descriptioneng}</p>
            <ul class="mt-auto flex flex-wrap pt-4">
              {#each p.tools as tool}
                <li class="mr-1.5 mt-2 rounded-full bg-orange-400/10 px-3 py-1 text-xs font-medium text-orange-300">
                  {tool}
                </li>
              {/each}
            </ul>
          </div>
        </a>
      </li>
    {/each}
  </ul>
</section>