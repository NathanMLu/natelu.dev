<script lang="ts">
    import "iconify-icon";

    import Navbar from "$lib/components/Navbar.svelte";
    import Footer from "$lib/components/Footer.svelte";
    import Points from "$lib/components/Points.svelte";
    import Spinner from "$lib/components/Spinner.svelte";
    import {loading} from "$lib/models/stores";
    import Toast from "$lib/components/Toast.svelte";
    import Quiz from "$lib/components/Quiz.svelte";
    import Toggler from "$lib/components/Toggler.svelte";
</script>

<div class="flex flex-col min-h-screen">
    {#if $loading === true}
        <Spinner></Spinner>
    {/if}

    <Toast/>
    <Quiz/>
    <Navbar/>
    <main class="flex-grow">
        <slot/>
    </main>
    <Points/>
    <Footer/>
    <Toggler/>
</div>
