<script>
    import { menuItems } from "$lib/menuItems";

    let menuOpen = false;

    function handleClick() {
        menuOpen = !menuOpen;
    }
</script>

<header class="sticky top-0 z-50 bg-white shadow-md">
    <div class="container mx-auto flex items-center justify-between py-4 px-4">
        <a href="/">
            <img src="/img/logo-laschivis-bordes.png" alt="Logo de Las Chivis" class="max-h-16" />
        </a>
        <div class="relative">
            <button aria-label="Abrir menú" on:click={handleClick}>
                <i class='bx text-4xl bx-menu'></i>
            </button>
            {#if menuOpen}
                <ul class="absolute right-0 top-12 w-48 rounded-md border-2 border-primary-500 bg-white py-2 shadow-lg">
                    {#each menuItems as categoria}
                        <li class="border-b border-gray-200 px-4 py-2 last:border-b-0">
                            <a on:click={handleClick} href="#{categoria.category}" class="block text-lg font-semibold uppercase text-primary-500 hover:text-primary-700 transition-colors">
                                {categoria.category}
                            </a>
                        </li>
                    {/each}
                </ul>
            {/if}
        </div>
    </div>
</header>