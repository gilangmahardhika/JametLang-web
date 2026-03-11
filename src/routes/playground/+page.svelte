<script lang="ts">
	import Playground from '$lib/components/Playground.svelte';
</script>

<svelte:head>
	<title>Playground - JametLang</title>
</svelte:head>

<div class="playground-page">
	<div class="container">
		<header class="page-header">
			<h1 class="hanacaraka">ꦥ꧀ꦭꦼꦪ꧀ꦒꦿꦺꦴꦤ꧀ꦢ꧀</h1>
			<h2>Playground</h2>
			<p>Coba kode JametLang langsung ing browser</p>
		</header>

		<Playground />

		<section class="info-section">
			<h3>Tentang Playground</h3>
			<div class="info-grid">
				<div class="info-card">
					<h4>🚀 Cepat</h4>
					<p>Jalanke kode langsung tanpa install</p>
				</div>
				<div class="info-card">
					<h4>📝 Conto</h4>
					<p>Pilih conto saka menu sing tersedia</p>
				</div>
				<div class="info-card">
					<h4>🔗 Share</h4>
					<p>Bagikenne kode karo kanca-kanca</p>
				</div>
			</div>
		</section>
	</div>
</div>

<style>
	.playground-page {
		padding: 2rem 0 3rem;
		background: var(--bg-primary, #FFF8E1);
		min-height: calc(100vh - 200px);
	}

	.page-header {
		text-align: center;
		margin-bottom: 2rem;
	}

	.page-header h1 {
		font-size: 2rem;
		color: var(--gold, #D4AF37);
		margin: 0 0 0.5rem 0;
	}

	.page-header h2 {
		font-size: 1.75rem;
		color: var(--brown-wood, #5D4037);
		margin: 0 0 0.5rem 0;
	}

	.page-header p {
		color: var(--text-secondary, #8D6E63);
		margin: 0;
	}

	.info-section {
		margin-top: 3rem;
		max-width: 800px;
		margin-left: auto;
		margin-right: auto;
	}

	.info-section h3 {
		text-align: center;
		font-size: 1.25rem;
		color: var(--brown-wood, #5D4037);
		margin-bottom: 1.5rem;
	}

	.info-grid {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
		gap: 1.5rem;
	}

	.info-card {
		background: var(--bg-secondary, #FFFFFF);
		border: 1px solid var(--border-color, #A1887F);
		border-radius: var(--radius-md, 8px);
		padding: 1.5rem;
		text-align: center;
	}

	.info-card h4 {
		font-size: 1.125rem;
		color: var(--brown-wood, #5D4037);
		margin: 0 0 0.5rem 0;
	}

	.info-card p {
		color: var(--text-secondary, #8D6E63);
		font-size: 0.875rem;
		margin: 0;
	}
</style>
