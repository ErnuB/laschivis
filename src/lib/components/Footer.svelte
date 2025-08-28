<script>
    import { fly } from "svelte/transition";
</script>

<footer 
    class="fixed bottom-0 left-0 w-full bg-black py-3 text-white z-40" 
    transition:fly={{ y: 200, duration: 500 }}
>
<div class="flex flex-col items-center justify-center mb-2">
    <a 
        href="tel:6672835819" 
        class="flex items-center gap-2 text-xl font-body font-semibold text-primary"
        aria-label="Llamar a Las Chivis"
    >
        <i class="bx bxs-phone-ring text-2xl"></i>
        <span>667-283-5819</span>
    </a>
</div>
    <div class="container mx-auto flex flex-wrap items-center justify-around gap-4 px-4">

        <a 
            href="https://www.facebook.com/Laschiviss/" 
            class="flex items-center gap-1 text-white hover:text-blue-500 transition-colors" 
            aria-label="Ir a Facebook de Las Chivis"
        >
            <i class='bxl bx-facebook-circle text-xl'></i>
            <span class="font-body text-sm">laschivis</span>
        </a>

        <a 
            href="https://www.instagram.com/chivisconquista/" 
            class="flex items-center gap-1 text-white hover:text-pink-500 transition-colors" 
            aria-label="Ir a Instagram de Las Chivis"
        >
            <i class="bxl bx-instagram text-xl"></i>
            <span class="font-body text-sm">chivisconquista</span>
        </a>

        <a 
            href="https://maps.app.goo.gl/Xam5BvXLM9RuYHXk6" 
            class="flex items-center gap-1 text-white hover:text-secondary transition-colors" 
            aria-label="Ver ubicación en Google Maps"
        >
            <i class='bx bxs-location text-xl'></i>
            <span class="font-body text-sm">Ubicación</span>
        </a>
    </div>
</footer>