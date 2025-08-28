<script>
    import { menuItems } from "$lib/menuItems";
    import Header from "$lib/components/Header.svelte";
    import Footer from "$lib/components/Footer.svelte";
    import Hero from "$lib/components/Hero.svelte";
    import MenuSection from "$lib/components/MenuSection.svelte";
</script>

<svelte:head>
    <title>Las Chivis - Hamburguesas, Dogos y Más</title>
    <meta name="description" content="Descubre el menú digital de Las Chivis. Hamburguesas, dogos, alitas y boneless con los mejores ingredientes y el sabor más original." />
    <meta property="og:title" content="Las Chivis - Menú Digital" />
    <meta property="og:description" content="Descubre nuestro delicioso menú de hamburguesas, dogos y más." />
    <meta property="og:image" content="/img/logo-laschivis.jpg" />
    <meta property="og:url" content="https://laschivis.alacarta.com.mx" />
    <meta name="keywords" content="hamburguesas, dogos, alitas, boneless, restaurante, comida rápida, Culiacán" />
</svelte:head>

<main>
    <Hero />
    <Header />
    {#each menuItems as categoria}
        <MenuSection category={categoria} />
    {/each}
</main>
<Footer />