<script>
    import { menuItems } from "$lib/menuItems";

    let menuOpen = false;

    function handleClick() {
        menuOpen = !menuOpen
    };

</script>
<h1 class="py-20 bg-red-600 text-white font-bold text-center text-8xl">MENÚ</h1>
<div class="p-15">
    <img src="/img/logo-laschivis-bordes.png" alt="">
</div>
<nav class="bg-white flex items-center py-2 gap-5 justify-between sticky top-0 w-full px-5 shadow-lg">
    <div class="">
        <a href="/">
            <img src="/img/logo-laschivis.svg" alt="" class="max-h-15">
        </a>
    </div>
    <div class="flex items-center justify-end grow">
        <span class="text-2xl">MENÚ</span>
        <span><i class='bx mt-2 text-3xl bx-arrow-right-stroke'  ></i> </span>
    </div>
    <div class="relative">
        <button aria-label="menú" on:click={handleClick}>
            <i class='bx text-4xl bx-menu'></i> 
        </button>
        {#if menuOpen}
            <ul class="absolute top-10 right-0 bg-white border-2 border-black rounded-md px-6 py-2">
            {#each menuItems as categoria}
            <li class="my-4 leading-4 uppercase text-lg font-semibold text-red-600 font-inter"><a on:click={handleClick} href="#{categoria.category}">{categoria.category}</a></li>
            <hr class="last:hidden">
            {/each}
            </ul>
        {/if}
    </div>
    
</nav>
{#each menuItems as categoria }
    {#if categoria.category === "ensaladas"}
    <section id="{categoria.category}" class="scroll-mt-20">
        <h2 class="mt-10 mb-5 font-inter uppercase text-center font-bold text-4xl">{categoria.category}</h2>
        <div class="grid grid-cols-2 gap-3 p-2 m-1 bg-black">
            {#each categoria.items as platillo}
                <div class="bg-white gap-2 last:col-span-2 py-3">
                    <div class="flex gap-2 justify-center mx-4 text-green-700 text-center font-bold">
                        <span class="uppercase">{platillo.nombre}</span>
                        <span>${platillo.precio}</span>
                    </div>
                    <p class="text-xs mx-1 text-center font-semibold">{platillo.descripcion}</p>
                </div>
            {/each}
        </div>
    </section>
    {:else if categoria.category === "de pollo"}
    <section id="{categoria.category}" class="scroll-mt-20">
        <h2 class="mt-10 mb-5 font-inter uppercase text-center font-black text-4xl">{categoria.category}</h2>
        <div class="grid grid-cols-2 gap-3 p-2 m-1 bg-red-600">
            {#each categoria.items as platillo}
                <div class="bg-black gap-2 py-3">
                    <div class="flex gap-2 justify-center mx-4 text-yellow-400 text-center font-bold">
                        <span class="uppercase">{platillo.nombre}
                            <span>${platillo.precio}</span>
                        </span>
                    </div>
                    <p class="text-xs text-white mx-2 text-center font-semibold">{platillo.descripcion}</p>
                </div>
            {/each}
        </div>
    </section>
    {:else if categoria.category === "hamburguesa de camarón"}
    <section id="{categoria.category}" class="scroll-mt-20 bg-black pb-3">
        <h2 class="mt-10 pt-3 font-inter uppercase text-center font-bold text-orange-400 text-2xl">{categoria.category}</h2>
        {#each categoria.items as platillo}
                    <div class="flex mx-4 text-yellow-300 gap-1 justify-center uppercase font-bold text-2xl">
                        <span class="uppercase">{platillo.nombre}</span>
                        <span>${platillo.precio}</span>
                    </div>
                    <span class="text-white mx-4 uppercase flex self-center text-center font-semibold">{platillo.descripcion}</span>
            {/each}
    </section>
    {:else if categoria.category === "extras" || categoria.category === "entradas"}
    <section id="{categoria.category}" class="scroll-mt-20">
        <h2 class="mt-10 mb-5 font-inter uppercase text-center font-bold text-4xl">{categoria.category}</h2>
        {#each categoria.items as platillo}
                    <div class="flex mx-4 text-red-700 gap-1 justify-center uppercase font-bold text-2xl my-2">
                        <span class="text-black">{platillo.nombre}</span>
                        <span class="grow"></span>
                        <span>${platillo.precio}</span>
                    </div>
            {/each}
    </section>
    {:else if categoria.category === "alitas y boneless"}
    <section id="{categoria.category}" class="scroll-mt-20 bg-red-600 py-4">
        {#each categoria.items as platillo}
            <div class="flex mx-4 text-yellow-300 gap-2 justify-center uppercase font-bold text-5xl my-2">
                <span class="">{platillo.nombre}</span>
                <span>${platillo.precio}</span>
            </div>
        {/each}
        <p class="text-center text-white uppercase font-bold font-inter pt-3">{categoria.description}</p>
    </section>
    {:else if categoria.category === "bebidas"}
    <section id="{categoria.category}" class="scroll-mt-20 mb-40">
        <h2 class="mt-10 mb-5 font-inter uppercase text-center font-bold text-4xl">{categoria.category}</h2>
        {#each categoria.items as platillo}
                    <div class="flex mx-4 text-red-700 gap-1 justify-center uppercase font-bold text-2xl my-2">
                        <span class="text-black">{platillo.nombre}</span>
                        <span class="font-semibold text-sm text-black mb-0.5 self-end uppercase">{platillo.descripcion}</span>
                        <span class="grow"></span>
                        <span>${platillo.precio}</span>
                    </div>
            {/each}
    </section>
    {:else}
    <section id="{categoria.category}" class="scroll-mt-20">
        <h2 class="mt-10 mb-5 font-inter uppercase text-center font-bold text-4xl">{categoria.category}</h2>
        {#each categoria.items as platillo}
                    <div class="flex mx-4 text-red-700 gap-4 justify-center uppercase font-bold text-2xl my-2">
                        <span>{platillo.nombre}</span>
                        <span>${platillo.precio}</span>
                    </div>
                    <p class="mx-10 text-center font-bold uppercase">{platillo.descripcion}</p>
            {/each}
    </section>
    {/if}
    {#if categoria.description && categoria.category != "alitas y boneless"}
    <h2 class="m-5 mb-20 font-inter uppercase text-center font-bold text-green-600">*{categoria.description}</h2>
    {/if}
{/each}

<footer class="fixed bottom-0 w-full bg-white pt-2 flex flex-col justify-center items-center">
    <h2 class="uppercase text-2xl text-center text-red-600 font-bold font-inter"><a href="tel:6672835819"><i class='bx text-xl bxs-phone'  ></i> ordena al: 667-283-5819</a></h2>
    <div class="flex flex-col bg-black w-full text-white font-bold font-inter items-center p-2">
        <p class="uppercase text-2xl">Siguenos en nuestras redes</p>
        <a href="https://www.facebook.com/Laschiviss/" class="flex items-center gap-2 text-xl"><i class='bxl bx-facebook-circle'></i> las chivis conquista</a>
        <a href="https://www.instagram.com/chivisconquista/" class="flex items-center gap-2 text-xl"><i class="bxl bx-instagram"></i>chivis conquista</a>
    </div>
</footer>