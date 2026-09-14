<script>
  // Svelte / SvelteKit component — shares design tokens with TeamSection.svelte,
  // FleetSection.svelte and ServicesSection.svelte (see layout.css @theme block).
  //
  // Photo paths/captions below are placeholders — point them at your own shots
  // in static/gallery/ and adjust categories to match your real events.

  /**
   * @typedef {{ id: string, src: string, alt: string, caption: string,
   *   category: 'Track Days'|'Prom Hire'|'Meets'|'Detailing' }} GalleryImage
   */

  /** @type {GalleryImage[]} */
  const gallery = [
    { id: 'g1', src: '/gallery/track-01.jpg', alt: 'Lightning on track', caption: 'Lightning, Trackday, June', category: 'Track Days' },
    { id: 'g2', src: '/gallery/prom-01.jpg', alt: 'Eunice at a prom pickup', caption: 'Eunice, Prom Season', category: 'Prom Hire' },
    { id: 'g3', src: '/gallery/meet-01.jpg', alt: 'MX-Impact meet lineup', caption: 'MX-Impact Summer Meet', category: 'Meets' },
    { id: 'g4', src: '/gallery/detail-01.jpg', alt: 'Close-up of freshly polished paintwork', caption: 'Eunice, Fresh Detail', category: 'Detailing' },
    { id: 'g5', src: '/gallery/track-02.jpg', alt: 'Cornering shot on track', caption: 'Apex, South Coast Circuit', category: 'Track Days' },
    { id: 'g6', src: '/gallery/prom-02.jpg', alt: 'Prom group photo beside the car', caption: 'Lightning, Class of 2026', category: 'Prom Hire' },
    { id: 'g7', src: '/gallery/meet-02.jpg', alt: 'Sunset at a car meet', caption: 'Golden Hour Meet-Up', category: 'Meets' },
    { id: 'g8', src: '/gallery/detail-02.jpg', alt: 'Wheel and brake detail shot', caption: 'Behind the Wheel Arch', category: 'Detailing' },
    { id: 'g9', src: '/gallery/track-03.jpg', alt: 'Convoy of cars leaving the track', caption: 'End of Session Convoy', category: 'Track Days' }
  ];

  const categories = ['All', 'Track Days', 'Prom Hire', 'Meets', 'Detailing'];

  let activeFilter = 'All';
  $: filtered = activeFilter === 'All' ? gallery : gallery.filter((g) => g.category === activeFilter);
</script>

<section class="bg-asphalt text-flag-white font-sans">
  <div
    class="h-3.5 [background-image:repeating-conic-gradient(var(--color-flag-white)_0_25%,var(--color-asphalt)_0_50%)] [background-size:14px_14px]"
    aria-hidden="true"
  ></div>

  <header class="text-center px-6 pt-14 pb-8">
    <span class="block font-display font-medium tracking-[0.15em] text-sm">On The Road & Track</span>
    <h2 class="font-display font-semibold uppercase text-[clamp(2.25rem,6vw,3.75rem)] leading-none tracking-wide mt-1 m-0">
      Gallery
    </h2>
    <div class="w-32 h-1 mx-auto mt-5 bg-gradient-to-r from-transparent via-race-red to-transparent"></div>
  </header>

  <div class="flex flex-wrap justify-center gap-2 px-6 mb-10">
    {#each categories as cat}
      <button
        type="button"
        on:click={() => (activeFilter = cat)}
        class="px-4 py-1.5 text-xs font-display uppercase tracking-wide border rounded-full transition-colors
          {activeFilter === cat
          ? 'bg-race-red border-race-red text-flag-white'
          : 'border-chrome text-flag-white/70 hover:border-race-red hover:text-race-red'}"
      >
        {cat}
      </button>
    {/each}
  </div>

  <ul class="list-none m-0 flex flex-wrap justify-center gap-4 max-w-6xl mx-auto px-6 pb-14">
    {#each filtered as photo (photo.id)}
      <li
        class="group relative basis-60 grow max-w-[280px] aspect-square overflow-hidden bg-black
          [clip-path:polygon(0_10px,10px_0,100%_0,100%_calc(100%-10px),calc(100%-10px)_100%,0_100%)]"
      >
        <img
          src={photo.src}
          alt={photo.alt}
          loading="lazy"
          class="w-full h-full object-cover transition-transform duration-300 group-hover:scale-105"
        />
        <div
          class="absolute inset-0 flex items-end p-3 bg-gradient-to-t from-asphalt/95 via-asphalt/10 to-transparent
            opacity-0 group-hover:opacity-100 transition-opacity duration-300"
        >
          <p class="font-display text-xs font-medium uppercase tracking-wide">{photo.caption}</p>
        </div>
      </li>
    {:else}
      <li class="text-flag-white/60 text-sm py-10">No photos in this category yet.</li>
    {/each}
  </ul>
</section>
