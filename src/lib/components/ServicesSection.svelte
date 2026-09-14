<script>
  // Svelte / SvelteKit component — shares design tokens with TeamSection.svelte
  // and FleetSection.svelte (see layout.css @theme block).
  //
  // Content below is placeholder based on what the Team/Fleet sections implied
  // (prom hire, track days, photoshoots) — swap for your real services/pricing.
  import { Sparkles, Flag, Camera, Heart, Users, Route } from '@lucide/svelte';

  /**
   * @typedef {{ id: string, icon: any, title: string, price: string,
   *   description: string, tone: 'red'|'blue'|'green'|'orange'|'purple' }} Service
   */

  /** @type {Service[]} */
  const services = [
    {
      id: 'prom',
      icon: Sparkles,
      title: 'Prom & Event Hire',
      price: 'From £120',
      tone: 'red',
      description:
        'Arrive in style. Lightning or Eunice, chauffeur-driven, with time for photos before the big entrance.'
    },
    {
      id: 'photo',
      icon: Camera,
      title: 'Photoshoot & Filming Hire',
      price: 'From £60',
      tone: 'orange',
      description:
        'Rent the cars as a backdrop for shoots, music videos, or content — studio pickup or on-location.'
    },
    {
      id: 'wedding',
      icon: Heart,
      title: 'Wedding Car Hire',
      price: 'From £150',
      tone: 'purple',
      description:
        'A classic roadster for the big day. Ribbon dressing included, second car available for the bridal party.'
    },
    {
      id: 'rides',
      icon: Users,
      title: 'Passenger Ride-Alongs',
      price: 'From £25',
      tone: 'green',
      description:
        "Never been in an MX5? Hop in for a guided ride along the south coast with one of the team."
    },
    {
      id: 'charity',
      icon: Route,
      title: 'Charity Events',
      price: 'From £40',
      tone: 'red',
      description:
        'Join a group convoy run through the best local roads, finishing with a meet-up and photos.'
    }
  ];

  // Static, fully-formed strings — see the note on this pattern in
  // TeamSection.svelte (Tailwind's scanner can't resolve template strings).
  const toneClasses = {
    red: { border: 'border-race-red', text: 'text-race-red', badge: 'bg-race-red' },
    blue: { border: 'border-blue-400', text: 'text-blue-400', badge: 'bg-blue-400' },
    green: { border: 'border-green-400', text: 'text-green-400', badge: 'bg-green-400' },
    orange: { border: 'border-caution', text: 'text-caution', badge: 'bg-caution' },
    purple: { border: 'border-purple-400', text: 'text-purple-400', badge: 'bg-purple-400' }
  };
</script>

<section class="bg-asphalt text-flag-white font-sans">
  <div
    class="h-3.5 [background-image:repeating-conic-gradient(var(--color-flag-white)_0_25%,var(--color-asphalt)_0_50%)] [background-size:14px_14px]"
    aria-hidden="true"
  ></div>

  <header class="text-center px-6 pt-14 pb-10">
    <span class="block font-display font-medium tracking-[0.15em] text-sm">What We Offer</span>
    <h2 class="font-display font-semibold uppercase text-[clamp(2.25rem,6vw,3.75rem)] leading-none tracking-wide mt-1 m-0">
      Our Services
    </h2>
    <div class="w-32 h-1 mx-auto mt-5 bg-gradient-to-r from-transparent via-race-red to-transparent"></div>
  </header>

  <ul class="list-none m-0 flex flex-wrap justify-center gap-6 max-w-6xl mx-auto px-6 pb-14">
    {#each services as service (service.id)}
      <li
        class="relative bg-panel border border-chrome basis-64 grow max-w-[320px] p-6 pt-8 transition-[border-color,transform] duration-200
          hover:border-race-red hover:-translate-y-1 focus-within:border-race-red
          motion-reduce:transition-none motion-reduce:hover:translate-y-0
          [clip-path:polygon(0_14px,14px_0,100%_0,100%_calc(100%-14px),calc(100%-14px)_100%,0_100%)]"
      >
        <span
          class="absolute top-0 left-0 z-10 w-12 h-12 grid place-items-center text-asphalt shadow-lg shadow-black/40
            {toneClasses[service.tone].badge}
            [clip-path:polygon(0_9px,9px_0,100%_0,100%_calc(100%-9px),calc(100%-9px)_100%,0_100%)]"
        >
          <svelte:component this={service.icon} size={22} strokeWidth={2} />
        </span>

        <h3 class="font-display font-medium uppercase tracking-wide text-lg pt-4 pl-2 mb-2 m-0">{service.title}</h3>
        <p class="text-sm leading-6 text-flag-white/75 pl-2 mb-4">{service.description}</p>

        <!-- <span
          class="inline-flex items-center pl-3 pr-3.5 py-1 text-xs font-semibold border rounded-full rounded-bl-none
            {toneClasses[service.tone].border} {toneClasses[service.tone].text}"
        >
          {service.price}
        </span> -->
      </li>
    {/each}
  </ul>
</section>
