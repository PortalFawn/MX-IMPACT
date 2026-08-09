<script>
	import { Menu } from "@lucide/svelte";

    import Logo from '$lib/assets/MX-IMPACT-CROPPED.webp';

    const links = [{
        'text':'Meet The Team',
        'href':'/meet-the-team'
    },
    {
        'text':'Meet The Fleet',
        'href':'/meet-the-fleet'
    }
]
</script>

<div class="drawer">
    <input id="my-drawer" type="checkbox" class="drawer-toggle lg:hidden" />
    <div class="drawer-content flex flex-col">
        <!-- Navbar -->
        <div class="navbar bg-base-100 w-full">
            <div class="flex-none md:hidden">
                <label for="my-drawer" aria-label="open sidebar" class="btn btn-square btn-ghost drawer-button">
                    <Menu />
                </label>
            </div>
            <div class="mx-2 flex-1 px-2">
                <a href="/"><img src={Logo} alt="Home Logo"></a>
            </div>
            <div class="hidden flex-none md:block">
            <ul class="menu menu-horizontal">
                <!-- Navbar menu content here -->
                {#each links as link}
                    <li class=""><a href="{link.href}">{link.text}</a></li>
                {/each}
            </ul>
            </div>
        </div>
    </div>
    <div class="drawer-side">
        <label for="my-drawer" aria-label="close sidebar" class="drawer-overlay"></label>
        <ul class="menu bg-base-200 min-h-full w-60 p-4">
            <!-- Sidebar content here -->
            {#each links as link}
                <li class=""><a href="{link.href}">{link.text}</a></li>
            {/each}
        </ul>
    </div>
</div>