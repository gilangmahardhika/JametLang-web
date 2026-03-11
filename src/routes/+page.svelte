<script lang="ts">
	import BatikPattern from '$lib/components/BatikPattern.svelte';
	import WayangOrnament from '$lib/components/WayangOrnament.svelte';
	import CodeBlock from '$lib/components/CodeBlock.svelte';
	import ArrowRight from 'lucide-svelte/icons/arrow-right';
	import Code from 'lucide-svelte/icons/code';
	import BookOpen from 'lucide-svelte/icons/book-open';
	import Download from 'lucide-svelte/icons/download';
	import Terminal from 'lucide-svelte/icons/terminal';

	const features = [
		{
			icon: Code,
			title: 'Sintaks Jawa',
			description: 'Tembung kunci lan variabel nganggo basa Jawa kanggo gampang dieling-eling.'
		},
		{
			icon: BookOpen,
			title: 'Dokumentasi Lengkap',
			description: 'Panduan lan conto lengkap kanggo mulai belajar JametLang.'
		},
		{
			icon: Terminal,
			title: 'Playground Online',
			description: 'Coba kode langsung ing browser tanpa perlu install apa-apa.'
		},
		{
			icon: Download,
			title: 'Gratis lan Open Source',
			description: 'JametLang kabeh gratis lan sumber terbuka kanggo komunitas.'
		}
	];

	const exampleCode = `/* Program Halo Dunia ing JametLang */
variabel pesan = "Halo, Dunia!";
nyerat(pesan);

variabel angka = 42;
nyerat("Nomere: " + angka);

/* Ngitung */
variabel hasil = 10 + 5;
nyerat("10 + 5 = " + hasil);`;
</script>

<svelte:head>
	<title>JametLang - Bahasa Pemrograman Basa Jawa</title>
	<meta name="description" content="JametLang adalah bahasa pemrograman dengan sintaks Bahasa Jawa yang mudah dipelajari" />
</svelte:head>

<div class="landing-page">
	<BatikPattern type="sekar-jagad" opacity={0.03} />

	<!-- Hero Section -->
	<section class="hero">
		<div class="container hero-content">
			<div class="hero-text">
				<h1 class="hero-title">
					<span class="hanacaraka">ꦗꦩꦺꦠ꧀ꦭꦁ</span>
					JametLang
				</h1>
				<p class="hero-subtitle">Bahasa Pemrograman Basa Jawa</p>
				<p class="hero-description">
					Belajar pemrograman nganggo basa Jawa. Sintaks sing gampang, dokumentasi lengkap,
				 lan komunitas sing support.
				</p>
				<div class="hero-actions">
					<a href="/tutorial" class="btn btn-primary">
						Mulai Belajar
						<ArrowRight size={18} />
					</a>
					<a href="/playground" class="btn btn-outline">
						Try Playground
					</a>
				</div>
			</div>
			<div class="hero-code">
				<CodeBlock code={exampleCode} language="javascript" title="conto.jmt" />
			</div>
		</div>
		<WayangOrnament size={80} position="center" />
	</section>

	<!-- Features Section -->
	<section class="features">
		<div class="container">
			<div class="section-header">
				<h2 class="section-title">Mengapa JametLang?</h2>
				<div class="gelung-decoration">
					<span></span><span></span><span></span>
				</div>
			</div>
			<div class="features-grid">
				{#each features as feature}
					{@const Icon = feature.icon}
					<div class="feature-card">
						<div class="feature-icon">
							<Icon size={32} />
						</div>
						<h3>{feature.title}</h3>
						<p>{feature.description}</p>
					</div>
				{/each}
			</div>
		</div>
	</section>

	<!-- CTA Section -->
	<section class="cta">
		<div class="container cta-content">
			<div class="cta-text">
				<h2 class="hanacaraka">ꦩꦸꦭ ꦧꦼꦭꦗꦂ</h2>
				<h3>Mulai Perjalananmu</h3>
				<p>
					Sugeng rawuh ing dunia JametLang. Kita wis siap mbantu panjenengan belajar
					bahasa pemrograman kanthi cara sing unik lan menarik.
				</p>
				<div class="cta-actions">
					<a href="/dokumentasi" class="btn btn-primary">Lihat Dokumentasi</a>
					<a href="/download" class="btn btn-secondary">Download</a>
				</div>
			</div>
			<WayangOrnament size={120} position="center" />
		</div>
	</section>
</div>

<style>
	.landing-page {
		position: relative;
		min-height: 100vh;
	}

	.hero {
		position: relative;
		min-height: 90vh;
		display: flex;
		align-items: center;
		padding: 3rem 0;
		background: linear-gradient(180deg, transparent 0%, rgba(93, 64, 55, 0.05) 100%);
	}

	.hero-content {
		display: grid;
		gap: 3rem;
		align-items: center;
	}

	.hero-text {
		max-width: 600px;
	}

	.hero-title {
		font-size: clamp(2.5rem, 8vw, 4rem);
		font-weight: 800;
		margin: 0 0 0.5rem 0;
		color: var(--brown-wood, #5D4037);
		line-height: 1.1;
	}

	.hero-title .hanacaraka {
		display: block;
		font-size: 0.4em;
		color: var(--gold, #D4AF37);
		margin-bottom: 0.25rem;
	}

	.hero-subtitle {
		font-size: clamp(1.25rem, 4vw, 1.75rem);
		color: var(--brown-light, #8D6E63);
		font-weight: 600;
		margin: 0 0 1.5rem 0;
	}

	.hero-description {
		font-size: 1.125rem;
		color: var(--text-secondary, #8D6E63);
		line-height: 1.7;
		margin: 0 0 2rem 0;
	}

	.hero-actions {
		display: flex;
		flex-wrap: wrap;
		gap: 1rem;
	}

	.hero-code {
		display: none;
	}

	.btn {
		display: inline-flex;
		align-items: center;
		gap: 0.5rem;
		padding: 0.875rem 1.75rem;
		border-radius: var(--radius-md, 8px);
		font-weight: 600;
		text-decoration: none;
		transition: all 0.3s;
		font-size: 1rem;
	}

	.btn-primary {
		background: linear-gradient(135deg, #D4AF37, #B8860B);
		color: #1A1A1A;
		border: none;
	}

	.btn-primary:hover {
		transform: translateY(-2px);
		box-shadow: 0 4px 12px rgba(212, 175, 55, 0.4);
	}

	.btn-outline {
		background: transparent;
		border: 2px solid var(--brown-light, #8D6E63);
		color: var(--brown-wood, #5D4037);
	}

	.btn-outline:hover {
		border-color: var(--gold, #D4AF37);
		background: rgba(212, 175, 55, 0.1);
	}

	.btn-secondary {
		background: var(--brown-wood, #5D4037);
		color: #F5E6C8;
		border: none;
	}

	.btn-secondary:hover {
		background: var(--brown-light, #8D6E63);
	}

	/* Features Section */
	.features {
		padding: 4rem 0;
		background: rgba(212, 175, 55, 0.05);
	}

	.section-header {
		text-align: center;
		margin-bottom: 3rem;
	}

	.section-title {
		font-size: 2.5rem;
		font-weight: 700;
		color: var(--brown-wood, #5D4037);
		margin: 0 0 1rem 0;
	}

	.gelung-decoration {
		display: flex;
		justify-content: center;
		gap: 0.5rem;
		margin-top: 1rem;
	}

	.gelung-decoration span {
		width: 40px;
		height: 3px;
		background: var(--gold, #D4AF37);
		border-radius: 2px;
	}

	.features-grid {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
		gap: 2rem;
	}

	.feature-card {
		background: var(--bg-secondary, #FFFFFF);
		border: 1px solid var(--border-color, #A1887F);
		border-radius: var(--radius-lg, 12px);
		padding: 2rem;
		text-align: center;
		transition: all 0.3s;
		position: relative;
		overflow: hidden;
	}

	.feature-card::before {
		content: '';
		position: absolute;
		top: 0;
		left: 0;
		right: 0;
		height: 4px;
		background: linear-gradient(90deg, var(--gold, #D4AF37), var(--gold-dark, #B8860B));
		transform: scaleX(0);
		transform-origin: left;
		transition: transform 0.3s;
	}

	.feature-card:hover::before {
		transform: scaleX(1);
	}

	.feature-card:hover {
		transform: translateY(-4px);
		box-shadow: var(--shadow-gold, 0 8px 24px rgba(212, 175, 55, 0.3));
		border-color: var(--gold, #D4AF37);
	}

	.feature-icon {
		width: 64px;
		height: 64px;
		margin: 0 auto 1.5rem;
		display: flex;
		align-items: center;
		justify-content: center;
		background: linear-gradient(135deg, rgba(212, 175, 55, 0.2), rgba(184, 134, 11, 0.2));
		border-radius: 50%;
		color: var(--brown-wood, #5D4037);
	}

	.feature-card h3 {
		font-size: 1.25rem;
		font-weight: 600;
		color: var(--brown-wood, #5D4037);
		margin: 0 0 0.75rem 0;
	}

	.feature-card p {
		color: var(--text-secondary, #8D6E63);
		line-height: 1.6;
		margin: 0;
	}

	/* CTA Section */
	.cta {
		padding: 5rem 0;
		background: linear-gradient(135deg, var(--brown-wood, #5D4037) 0%, var(--brown-light, #8D6E63) 100%);
		position: relative;
		overflow: hidden;
	}

	.cta-content {
		display: flex;
		flex-direction: column;
		align-items: center;
		text-align: center;
		gap: 2rem;
	}

	.cta-text h2 {
		font-size: 2rem;
		color: var(--gold, #D4AF37);
		margin: 0 0 0.5rem 0;
	}

	.cta-text h3 {
		font-size: 1.75rem;
		color: #F5E6C8;
		margin: 0 0 1rem 0;
	}

	.cta-text p {
		color: rgba(245, 230, 200, 0.9);
		font-size: 1.125rem;
		line-height: 1.7;
		max-width: 600px;
		margin: 0 0 2rem 0;
	}

	.cta-actions {
		display: flex;
		flex-wrap: wrap;
		gap: 1rem;
		justify-content: center;
	}

	@media (min-width: 768px) {
		.hero-content {
			grid-template-columns: 1fr 1fr;
		}

		.hero-code {
			display: block;
		}

		.features-grid {
			grid-template-columns: repeat(2, 1fr);
		}
	}

	@media (min-width: 1024px) {
		.features-grid {
			grid-template-columns: repeat(4, 1fr);
		}
	}
</style>
