<script>
    import { quintOut } from "svelte/easing";
    import { fly } from "svelte/transition";
    
    // La URL de la imagen que se mostrará en el modal.
    export let imageUrl = "";

    // Función para cerrar el modal.
    export let closeModal = () => {};

    // Función que maneja el cierre del modal al presionar la tecla Esc.
    function handleKeyDown(event) {
        if (event.key === 'Escape') {
            closeModal();
        }
    }
</script>

<div
    class="fixed inset-0 z-50 flex items-center justify-center bg-black/80 p-4"
    on:click={closeModal}
    on:keydown={handleKeyDown}
    role="dialog"
    aria-modal="true"
    aria-label="Modal de imagen ampliada"
    tabindex="-1"
    transition:fly={{ y: -20, duration: 250, easing: quintOut }}
>
    <div 
        class="relative max-w-3xl w-full rounded-lg shadow-xl overflow-hidden"
        on:click|stopPropagation
        on:keydown|stopPropagation
        role="button"
        tabindex="0"
    >
        <button 
            on:click={closeModal}
            on:keydown={closeModal}
            class="absolute top-4 right-4 z-10 text-red-600 text-shadow-md text-shadow-black transition-colors"
            aria-label="Cerrar modal"
        >
            <i class="bx bx-x text-4xl"></i>
        </button>

        <img 
            src={imageUrl} 
            alt="Vista ampliada del platillo" 
            class="w-full h-auto object-cover"
        />
    </div>
</div>