<script>
    import ImageModal from "./ImageModal.svelte";

    export let item;
    
    // Estado del modal. Por defecto está cerrado.
    let isModalOpen = false;

    // Función para abrir el modal.
    function openModal() {
        isModalOpen = true;
    }
    
    // Función para cerrar el modal.
    function closeModal() {
        isModalOpen = false;
    }
</script>

<div class="rounded-lg border border-gray-200 bg-white/80 p-4 shadow-md transition-shadow hover:shadow-xl">
    <div class="flex items-center justify-between gap-4">
        <h3 class="flex-1 text-xl font-semibold text-gray-800 font-heading">
            {#if item.imagen}
                <button on:click={openModal} class="flex items-center gap-2 text-left hover:text-primary-600 transition-colors">
                    <span>{item.nombre}</span>
                    <i class="bx bx-camera text-2xl"></i>
                </button>
            {:else}
                <span>{item.nombre}</span>
            {/if}
        </h3>
        <span class="text-2xl font-bold text-primary-500 font-heading">${item.precio}</span>
    </div>

    {#if item.descripcion}
        <p class="mt-2 text-sm text-gray-600 font-body leading-relaxed">{item.descripcion}</p>
    {/if}
</div>

{#if isModalOpen}
    <ImageModal imageUrl={item.imagen} {closeModal} />
{/if}