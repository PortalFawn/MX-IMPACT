<script>
  // Svelte 5 / SvelteKit component — Tailwind + daisyUI theme tokens
  // (see tailwind.config.js for the color/font extensions this relies on)
  import { Car, Gauge, Cog, Settings2, Zap } from '@lucide/svelte';

  /**
   * @typedef {{ label: string, value: string, icon: any }} StatRow
   * @typedef {{ id: string, tone: 'red'|'blue', name: string, photo: string,
   *   plate?: string, stats: StatRow[], intro: string, paragraphs: string[],
   *   border: 'dashed'|'dotted' }} FleetCar
   */

  import Eunice from '$lib/assets/Fleet/Eunice.webp';
  import Lightning from '$lib/assets/Fleet/Lightning.webp';

  /** @type {FleetCar[]} */
  const fleet = [
    {
      id: 'lightning',
      tone: 'red',
      name: 'Lightning',
      photo: Lightning,
      border: 'dashed',
      stats: [
        { label: 'Rear Wheel Drive', value: '', icon: Car },
        { label: 'Top Speed', value: '127mph', icon: Gauge },
        { label: '', value: '1598cc / 155hp', icon: Cog },
        { label: '', value: '5 Speed Manual', icon: Settings2 }
      ],
      intro: 'Meet "Lightning"',
      paragraphs: [
        `Underneath all the flashy vinyls he is a 1998 Mazda MX5 registered in Woolston, Southampton back in 1998.`,
        `The first year of the 2nd generation MX5s sadly losing the all-important "pop up" headlights, instead using a safer and more aerodynamic design since the legislation became stricter on pedestrian safety (the pop-ups were iconic but a bit pointy around the edges).`,
        `He's been on plenty of adventures around the UK, but his home has always been the south coast.`
      ]
    },
    {
      id: 'eunice',
      tone: 'blue',
      name: 'Eunice',
      photo: Eunice,
      border: 'dotted',
      stats: [
        { label: 'Rear Wheel Drive', value: '', icon: Car },
        { label: 'Top Speed', value: '115mph', icon: Gauge },
        { label: '', value: '1590cc / 115hp', icon: Cog },
        { label: '', value: '5 Speed Manual', icon: Settings2 }
      ],
      intro: 'Meet "Eunice" the Eunos Roadster',
      paragraphs: [
        `Built by Mazda under the now-defunct Eunos sub-brand in Hiroshima, Japan, 1989, and imported to the UK in 2001.`,
        `Much like any 1st generation MX5, but with a few (at the time) premium options such as A/C, power windows, and a slightly more powerful engine.`,
        `She is our baby — a now-classic car fast approaching 40 years old and still looked after, constantly undergoing restoration work to keep her on the roads in the best possible condition.`
      ]
    }
  ];

  // Static, fully-formed class strings per tone/border — see the note on this
  // pattern in TeamSection.svelte. Both the color and the outline-style are
  // data-driven per car, so a third car is a data change, not a CSS change.
  const toneClasses = {
    red: { text: 'text-race-red', outline: 'outline-race-red', border: 'border-race-red' },
    blue: { text: 'text-race-blue', outline: 'outline-race-blue', border: 'border-race-blue' }
  };
  const borderStyleClasses = {
    dashed: 'outline-dashed',
    dotted: 'outline-dotted'
  };
</script>

<section class="grid grid-cols-[32px_1fr_32px] bg-asphalt text-flagWhite font-sans">
  <div
    class="[background-image:repeating-conic-gradient(theme(colors.flagWhite)_0_25%,theme(colors.asphalt)_0_50%)] [background-size:16px_16px]"
    aria-hidden="true"
  ></div>

  <div class="px-6 pt-10 pb-14 max-w-6xl mx-auto w-full">
    <header class="text-center mb-8">
      <span class="block font-display font-medium tracking-[0.15em] text-sm">Meet Our</span>
      <h2 class="font-display font-bold uppercase text-[clamp(2.5rem,7vw,4rem)] leading-none mt-1 m-0">Fleet</h2>
      <div class="w-32 h-1 mx-auto mt-5 bg-gradient-to-r from-transparent via-race-red to-transparent"></div>
      
      <div
        class="w-64 h-1 mx-auto mt-4 mb-5
          [background-image:repeating-linear-gradient(-20deg,theme(colors.raceRed)_0_10px,transparent_10px_14px)]"
      ></div>

      <div class="flex items-center justify-center gap-3" aria-hidden="true">
        <span class="w-5 h-5 bg-raceRed rounded-t-full rounded-b-sm"></span>
        <svg viewBox="0 0 64 44" class="w-[72px] h-[50px]">
          <g transform="translate(4 6) rotate(-18)">
            <path d="M0 0 L26 0 L26 18 L0 18 Z" class="fill-flagWhite" />
            <line x1="0" y1="0" x2="0" y2="30" class="stroke-flagWhite stroke-2" />
          </g>
          <g transform="translate(60 6) rotate(18) scale(-1 1)">
            <path d="M0 0 L26 0 L26 18 L0 18 Z" class="fill-flagWhite" />
            <line x1="0" y1="0" x2="0" y2="30" class="stroke-flagWhite stroke-2" />
          </g>
        </svg>
        <span class="w-5 h-5 bg-raceBlue rounded-t-full rounded-b-sm"></span>
      </div>
    </header>

    <div class="grid grid-cols-1 md:grid-cols-2 gap-10">
      {#each fleet as car, i (car.id)}
        <article>
          <div class="grid grid-cols-2 gap-3 mb-6" class:[direction:rtl]={i === 1}>
            <figure class="m-0 bg-plate p-2 pb-0 [direction:ltr]">
              <img src={car.photo} alt={car.name} loading="lazy" class="w-full aspect-[4/3] object-cover block" />
              <figcaption
                class="font-display font-bold uppercase text-asphalt flex items-center justify-center flex-wrap gap-1.5 py-2 text-lg"
              >
                {#if car.tone === 'red'}<Zap size={16} strokeWidth={2.5} />{/if}
                {car.name}
                {#if car.tone === 'red'}<Zap size={16} strokeWidth={2.5} />{/if}
              </figcaption>
            </figure>

            <div
              class="bg-plate text-asphalt p-2.5 outline-4 outline-offset-4 [direction:ltr] {toneClasses[car.tone].outline} {borderStyleClasses[car.border]}"
            >
              <div class="font-display font-bold uppercase text-center pt-1 pb-2 mb-2.5 border-t-4 border-asphalt/80">
                Stats
              </div>
              <ul class="list-none m-0 p-0 flex flex-col gap-2">
                {#each car.stats as row}
                  <li class="flex items-center gap-2 text-[0.72rem] font-bold uppercase leading-tight">
                    <svelte:component this={row.icon} size={20} strokeWidth={1.75} class="shrink-0" />
                    <span>{row.label}{#if row.label && row.value}<br />{/if}{row.value}</span>
                  </li>
                {/each}
              </ul>
            </div>
          </div>

          <div
            class="flex items-center justify-center gap-2.5 border-2 font-display italic font-medium capitalize
              px-4 py-2 mb-4 [clip-path:polygon(14px_0,100%_0,calc(100%-14px)_100%,0_100%)] {toneClasses[car.tone].text} {toneClasses[car.tone].border}"
          >
            <span class="font-bold">«</span>
            <span>{car.intro}</span>
            <span class="font-bold">»</span>
          </div>

          {#each car.paragraphs as p}
            <p class="text-sm leading-7 text-flagWhite/80 text-center mb-4">{p}</p>
          {/each}
        </article>
      {/each}
    </div>

    <figure class="mx-auto mt-10 max-w-xs bg-flagWhite p-2.5 pb-0 shadow-2xl shadow-black/50 -rotate-1">
      <img
        src="/fleet/lightning-and-eunice.jpg"
        alt="Lightning and Eunice parked together"
        loading="lazy"
        class="w-full aspect-[4/3] object-cover block"
      />
      <figcaption class="text-asphalt text-xs text-center italic px-1.5 pt-2.5 pb-3.5">
        As of right now Lightning is currently available for booking year round, while Eunice undergoes some work
        ready for prom season!
      </figcaption>
    </figure>
  </div>

  <div
    class="[background-image:repeating-conic-gradient(theme(colors.flagWhite)_0_25%,theme(colors.asphalt)_0_50%)] [background-size:16px_16px]"
    aria-hidden="true"
  ></div>
</section>
