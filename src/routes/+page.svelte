<script lang="ts">
    import {socials} from "$lib/models/contact";
</script>

<main class="relative min-h-screen w-full flex items-center justify-center bg-secondary dark:bg-dark text-dark dark:text-white px-6">
    <a
        href={socials.linkedin}
        rel="noreferrer"
        class="text-lg sm:text-xl font-semibold tracking-tight text-dark dark:text-white hover:text-linkedin dark:hover:text-wave-two underline underline-offset-4 decoration-dark/30 dark:decoration-white/30 hover:decoration-current transition-colors"
    >
        linkedin.com/in/natelumax ↗
    </a>

    <a
        href="/old"
        data-sveltekit-preload-data="off"
        class="fixed bottom-3 right-3.5 text-[10px] leading-none text-dark/40 dark:text-white/40 hover:text-dark/80 dark:hover:text-white/80 transition-colors select-none"
    >
        old site
    </a>
</main>
