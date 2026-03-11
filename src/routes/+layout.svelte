<script lang="ts">
	import Header from '$lib/components/Header.svelte';
	import Footer from '$lib/components/Footer.svelte';
	import '../lib/styles/javanese.css';

	let { children } = $props();
</script>

<svelte:head>
	<meta charset="utf-8" />
	<meta name="viewport" content="width=device-width, initial-scale=1" />
	<title>JametLang - Bahasa Pemrograman Basa Jawa</title>
	<meta name="description" content="JametLang adalah bahasa pemrograman dengan sintaks Bahasa Jawa" />
</svelte:head>

<div class="app-wrapper">
	<Header />
	<main class="main-content">
		{@render children()}
	</main>
	<Footer />
</div>

<style>
	.app-wrapper {
		display: flex;
		flex-direction: column;
		min-height: 100vh;
	}

	.main-content {
		flex: 1;
		position: relative;
	}
</style>
