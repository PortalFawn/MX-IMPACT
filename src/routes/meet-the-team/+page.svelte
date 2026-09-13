<script>
  // Svelte 5 / SvelteKit component
  // Requires: lucide-svelte, daisyUI (as a Tailwind plugin)
  // Fonts: Oswald (display/names) + Inter (body/roles) — see setup notes below
  import { Flag, Wrench, Car, Trophy } from '@lucide/svelte';

  import Skye from '$lib/assets/team/skye.webp';
  import Robbie from '$lib/assets/team/robbie.webp';
  import Ethan from '$lib/assets/team/ethan.webp';
  import Josh from '$lib/assets/team/josh.webp';
  import Lewis from '$lib/assets/team/josh.webp';

  /**
   * @typedef {{ id: string, name: string, number: string, photo: string,
   *   roles: { label: string, tone: 'red'|'blue'|'green'|'orange'|'purple' }[],
   *   icon: any }} Driver
   */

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

  const toneMap = {
    red: 'border-[--c-red] text-[--c-red]',
    blue: 'border-[#3aa0ff] text-[#3aa0ff]',
    green: 'border-[#33c46a] text-[#33c46a]',
    orange: 'border-[--c-amber] text-[--c-amber]',
    purple: 'border-[#b06bf2] text-[#b06bf2]'
  };
</script>

<section class="team-section">
  <!-- checkered edge, drawn not imaged -->
  <div class="checker-strip" aria-hidden="true"></div>

  <header class="team-header">
    <span class="eyebrow"><Flag size={16} strokeWidth={2.5} /> Our lineup</span>
    <h2 class="team-title">Meet the team</h2>
    <div class="title-rule" aria-hidden="true"></div>
  </header>

  <ul class="driver-grid">
    {#each team as driver (driver.id)}
      <li class="driver-panel">
        <!-- <span class="driver-number">{driver.number}</span> -->

        <div class="driver-photo">
          <img src={driver.photo} alt={driver.name} loading="lazy" />
        </div>

        <div class="driver-body">
          <h3 class="driver-name">{driver.name}</h3>

          <div class="pennants">
            {#each driver.roles as role}
              <span class="pennant {toneMap[role.tone]}">
                <svelte:component this={driver.icon} size={12} strokeWidth={2.5} />
                {role.label}
              </span>
            {/each}
          </div>
        </div>
      </li>
    {/each}
  </ul>

  <div class="checker-strip" aria-hidden="true"></div>
</section>

<style>
  .team-section {
    --c-bg: #0b0b0c;
    --c-panel: #161618;
    --c-line: #3a3a3e;
    --c-red: #d81324;
    --c-amber: #f2a900;
    --c-white: #f2f2ee;

    background: var(--c-bg);
    color: var(--c-white);
    padding-block: 0;
    font-family: 'Inter', system-ui, sans-serif;
  }

  /* coded checkered flag strip */
  .checker-strip {
    height: 14px;
    background-image: repeating-conic-gradient(
      var(--c-white) 0% 25%,
      var(--c-bg) 0% 50%
    );
    background-size: 14px 14px;
  }

  .team-header {
    text-align: center;
    padding: 3.5rem 1.5rem 2.5rem;
  }

  .eyebrow {
    display: inline-flex;
    align-items: center;
    gap: 0.4rem;
    color: var(--c-red);
    font-size: 0.85rem;
    font-weight: 600;
    letter-spacing: 0.02em;
    margin-bottom: 0.75rem;
  }

  .team-title {
    font-family: 'Oswald', 'Inter', sans-serif;
    font-weight: 600;
    text-transform: uppercase;
    font-size: clamp(2.25rem, 6vw, 3.75rem);
    letter-spacing: 0.02em;
    line-height: 1;
    margin: 0;
  }

  .title-rule {
    width: 120px;
    height: 4px;
    margin: 1.25rem auto 0;
    background: linear-gradient(90deg, transparent, var(--c-red), transparent);
  }

  .driver-grid {
    list-style: none;
    margin: 0;
    padding: 0 1.5rem 3.5rem;
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
    gap: 1.5rem;
    max-width: 1180px;
    margin-inline: auto;
  }

  .driver-panel {
    position: relative;
    background: var(--c-panel);
    border: 1px solid var(--c-line);
    /* livery-cut corners instead of a uniform border-radius */
    clip-path: polygon(
      0 12px, 12px 0,
      100% 0, 100% calc(100% - 12px),
      calc(100% - 12px) 100%, 0 100%
    );
    padding-bottom: 1.25rem;
    transition: border-color 0.2s ease, transform 0.2s ease;
  }

  .driver-panel:hover,
  .driver-panel:focus-within {
    border-color: var(--c-red);
    transform: translateY(-4px);
  }

  .driver-number {
    position: absolute;
    top: -14px;
    left: -14px;
    z-index: 2;
    width: 40px;
    height: 40px;
    display: grid;
    place-items: center;
    background: var(--c-amber);
    color: var(--c-bg);
    font-family: 'Oswald', sans-serif;
    font-weight: 700;
    font-size: 1.05rem;
    clip-path: polygon(0 8px, 8px 0, 100% 0, 100% calc(100% - 8px), calc(100% - 8px) 100%, 0 100%);
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.4);
  }

  .driver-photo {
    aspect-ratio: 4 / 5;
    overflow: hidden;
    background: #000;
  }

  .driver-photo img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
  }

  .driver-body {
    padding: 1rem 1.1rem 0;
    text-align: center;
  }

  .driver-name {
    font-family: 'Oswald', sans-serif;
    font-weight: 500;
    text-transform: uppercase;
    letter-spacing: 0.03em;
    font-size: 1.15rem;
    margin: 0 0 0.65rem;
  }

  .pennants {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.4rem;
  }

  /* pennant tag — nods to the bunting-flag motif without using an image */
  .pennant {
    display: inline-flex;
    align-items: center;
    gap: 0.35rem;
    padding: 0.25rem 0.75rem 0.25rem 0.6rem;
    font-size: 0.7rem;
    font-weight: 600;
    font-style: italic;
    border: 1px solid;
    border-radius: 999px 999px 999px 0;
    background: rgba(255, 255, 255, 0.02);
  }

  @media (prefers-reduced-motion: reduce) {
    .driver-panel {
      transition: none;
    }
  }
</style>
