<script>
  // Svelte 5 / SvelteKit component — Tailwind + daisyUI theme tokens
  // (see layout.css @theme block for the color/font extensions this relies on)
  import { Flag, Wrench, Car, Trophy } from '@lucide/svelte';

  /**
   * @typedef {{ id: string, name: string, number: string, photo: string,
   *   roles: { label: string, tone: 'red'|'blue'|'green'|'orange'|'purple' }[],
   *   icon: any }} Driver
   */

  import Skye from '$lib/assets/Team/skye.webp';
  import Robbie from '$lib/assets/Team/robbie.webp';
  import Ethan from '$lib/assets/Team/ethan.webp';
  import Josh from '$lib/assets/Mx Impact.jpg';
  import Lewis from '$lib/assets/Team/josh.webp';


  /** @type {Driver[]} */
  const team = [
    {
      id: 'robbie',
      name: 'Robbie',
      number: '01',
      photo: Robbie,
      icon: Trophy,
      roles: [
        { label: 'Managing Director', tone: 'red' },
        { label: 'Lead Driver', tone: 'red' }
      ]
    },
    {
      id: 'ethan',
      name: 'Ethan',
      number: '02',
      photo: Ethan,
      icon: Wrench,
      roles: [{ label: 'Chief of TT', tone: 'green' }]
    },
    {
      id: 'skye',
      name: 'Skye',
      number: '03',
      photo: Skye,
      icon: Trophy,
      roles: [
        { label: 'Managing Director', tone: 'blue' },
        { label: 'Driver', tone: 'blue' }
      ]
    },
    {
      id: 'lewis',
      name: 'Lewis',
      number: '04',
      photo: Lewis,
      icon: Car,
      roles: [{ label: 'Driver', tone: 'orange' }]
    },
    {
      id: 'josh',
      name: 'Josh',
      number: '05',
      photo: Josh,
      icon: Car,
      roles: [
        { label: 'MX5 Enthusiast', tone: 'purple' },
        { label: 'Driver', tone: 'purple' }
      ]
    }
  ];

  // Full, static class strings per tone — Tailwind's JIT scanner only picks up
  // classes it can find literally in source, so these can't be built from a
  // template string like `border-${tone}` at runtime.
  const toneClasses = {
    red: 'border-race-red text-race-red',
    blue: 'border-blue-400 text-blue-400',
    green: 'border-green-400 text-green-400',
    orange: 'border-caution text-caution',
    purple: 'border-purple-400 text-purple-400'
  };
</script>

<section class="bg-asphalt text-flag-white font-sans">
  <!-- checkered edge — arbitrary properties, still authored entirely in Tailwind -->
  <!-- <div
    class="h-3.5 [background-image:repeating-conic-gradient(var(--color-flag-white)_0_25%,var(--color-asphalt)_0_50%)] [background-size:14px_14px]"
    aria-hidden="true"
  ></div> -->

  <header class="text-center px-6 pt-14 pb-10">
    <span class="inline-flex items-center gap-1.5 text-race-red text-sm font-semibold tracking-wide mb-3">
      <Flag size={16} strokeWidth={2.5} /> Our lineup
    </span>
    <h2 class="font-display font-semibold uppercase text-[clamp(2.25rem,6vw,3.75rem)] leading-none tracking-wide m-0">
      Meet the team
    </h2>
    <div class="w-32 h-1 mx-auto mt-5 bg-gradient-to-r from-transparent via-race-red to-transparent"></div>
  </header>

  <ul class="list-none m-0 flex flex-wrap justify-center gap-6 max-w-6xl mx-auto px-6 pb-14">
    {#each team as driver (driver.id)}
      <li
        class="relative bg-panel border border-chrome pb-5 basis-44 grow max-w-[220px] transition-[border-color,transform] duration-200
          hover:border-race-red hover:-translate-y-1 focus-within:border-race-red
          motion-reduce:transition-none motion-reduce:hover:translate-y-0
          [clip-path:polygon(0_12px,12px_0,100%_0,100%_calc(100%-12px),calc(100%-12px)_100%,0_100%)]"

      >

        <div class="aspect-[4/5] overflow-hidden bg-black">
          <img src={driver.photo} alt={driver.name} loading="lazy" class="w-full h-full object-cover block" />
        </div>

        <div class="px-4 pt-4 text-center">
          <h3 class="font-display font-medium uppercase tracking-wide text-lg mb-2.5 m-0">{driver.name}</h3>

          <div class="flex flex-col items-center gap-1.5">
            {#each driver.roles as role}
              <span
                class="inline-flex items-center gap-1.5 pl-2.5 pr-3 py-1 text-[0.7rem] font-semibold italic
                  border rounded-full rounded-bl-none bg-white/[0.02] {toneClasses[role.tone]}"
              >
                <svelte:component this={driver.icon} size={12} strokeWidth={2.5} />
                {role.label}
              </span>
            {/each}
          </div>
        </div>
      </li>
    {/each}
  </ul>
</section>
