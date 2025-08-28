<script>
    import MenuItem from "./MenuItem.svelte";
    export let category;
</script>

<section id="{category.category}" class="scroll-mt-24 py-8 px-4 last:mb-60">
    <div class="container mx-auto">
        <h2 class="mb-6 text-center text-4xl font-bold uppercase text-primary font-roboto">{category.category}</h2>
        <div class="grid gap-3 md:grid-cols-2 lg:grid-cols-3">
            {#each category.items as item}
            <MenuItem {item} />
            {/each}
        </div>
        {#if category.description}
            <p class="mb-8 mt-4 text-center text-sm text-secondary uppercase font-body">*{category.description}</p>
        {/if}
    </div>
</section>