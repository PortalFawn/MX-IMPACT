<script>

import ServicesSection from "$lib/components/ServicesSection.svelte";

</script>


<main class="min-h-95 bg-base-200">
    <div class="hero w-full min-h-90 md:min-h-screen bg-cover bg-no-repeat bg-bottom bg-[url($lib/assets/front-page-img.webp)]">
        <div class="hero-overlay"></div>
        <div class="hero-content primary-content text-center">
            <div class="max-w-md">
            <h1 class="mb-5 text-5xl font-bold" >MX-Impact</h1>
            <p class="mb-5">
                Specialising in Cars themed events and supprise visits!
            </p>
            </div>
        </div>
    </div>

    <div class="hero min-h-90 md:min-h-screen">
        <div class="hero-content text-center">
            <div class="max-w-lg">
                <h1 class="mb-5 text-3xl font-bold">Who Are We?</h1>
                <p class="mb-5 p-2 bg-plate text-asphalt">Here at MX-Impact we pride ourselves in providing unique experiences
and Prom vehicles you are garunteed to stand out in!
<br>
We are based on the south coast in Hampshire and can travel to
neighbouring counties too! We currently have 2 vehicles available to
hire with our most well known being “Lightning” our Mk2 MX5.
<br>
Continue browsing our site and social media to find out more and see
what our past clients think! </p>
                <a class="btn btn-primary" href='/meet-the-team'>Meet our Team</a>
            </div>
        </div>
    </div>

    <ServicesSection />

    <!-- <div class="hero min-h-90 md:min-h-screen">
        <div class="hero-content text-center">
            <div class="max-w-md">
                <h1>Our Services</h1>
            </div>
        </div>
    </div> -->

    <div class="hero min-h-90 md:min-h-screen">
        <div class="hero-content text-center">
            <div class="max-w-md">
                <h1>Get In Contact</h1>
            </div>
        </div>
    </div>

    <div class="hero min-h-90 md:min-h-screen">
        <div class="hero-content text-center">
            <div class="max-w-md">
                <h1>What Our Clients Think</h1>
            </div>
        </div>
    </div>
</main>