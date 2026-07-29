<script>
    /** @type {import('./$types').PageProps} */
    let { data } = $props();

    const TEAM = [
        {
            name:'Robbie',
            job:'Managing Director',
            img:'src/lib/assets/robbie.webp',
            desc:'',
            isDriver:1
        },
        {
            name:'Skye',
            job:'Sales and Marketing Director',
            img:'src/lib/assets/skye.webp',
            desc:'',
            isDriver:0
        },
        {
            name:'Ethan',
            job:'IT and Web Development',
            img:'src/lib/assets/ethan.webp',
            desc:'',
            isDriver:1
        },
        {
            name:'Josh',
            job:'Vibes Officer',
            img:'src/lib/assets/skye.webp',
            desc:'',
            isDriver:1
        },
        {
            name:'Lewis',
            job:'',
            img:'src/lib/assets/skye.webp',
            desc:'',
            isDriver:1
        },
    ];

</script>

<main class="min-h-95 bg-base-200">
    <div class="hero w-full min-h-90 md:min-h-screen bg-cover bg-no-repeat bg-bottom bg-[url($lib/assets/meet-the-team.webp)]">
        <div class="hero-overlay"></div>
        <div class="hero-content primary-content text-center">
            <div class="max-w-md">
            <h1 class="mb-5 text-5xl font-bold">Our Team</h1>
            <p class="mb-5">
                Provident cupiditate voluptatem et in. Quaerat fugiat ut assumenda excepturi exercitationem
                quasi. In deleniti eaque aut repudiandae et a id nisi.
            </p>
            </div>
        </div>
    </div>
    <div class="flex flex-wrap">
        <!-- this will contain the team - see Canva meet the team for design -->
         {#each TEAM as person}
         <div class="mx-auto min-w-sm my-14">
            <div class="avatar">
            <div class="w-50 mask-circle" >
                <img src="src/lib/assets/{person.name}.webp" alt='{person.name} image'>
            </div>
            </div>
            <p class="text-3xl font-bold">{person.name}</p>
            <p>{person.job}</p>
         </div>
         {/each}
    </div>
</main>