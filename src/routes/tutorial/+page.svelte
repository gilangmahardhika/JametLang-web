<script lang="ts">
	import TutorialCard from '$lib/components/TutorialCard.svelte';
</script>

<svelte:head>
	<title>Tutorial - JametLang</title>
</svelte:head>

<div class="tutorial-page">
	<div class="container">
		<header class="tutorial-header">
			<h1 class="hanacaraka">ꦠꦸꦠꦺꦴꦫꦶꦦ꧀</h1>
			<h2>Tutorial JametLang</h2>
			<p>Belajar JametLang saka dasar nganti lancang</p>
		</header>

		<div class="tutorial-section">
			<h3>Tutorial Dasar</h3>
			<div class="tutorial-grid">
				<TutorialCard
					title="Pengenalan JametLang"
					description="Pelajari apa iku JametLang lan kenapa perlu belajar."
					duration="5 menit"
					level="pemula"
					slug="pengenalan"
				/>
				<TutorialCard
					title="Variabel lan Jinis Data"
					description="Mengenal variabel lan jinis data ing JametLang."
					duration="10 menit"
					level="pemula"
					slug="variabel"
				/>
				<TutorialCard
					title="Input lan Output"
					description="Cara menerima input lan menampilkan output."
					duration="8 menit"
					level="pemula"
					slug="input-output"
				/>
			</div>
		</div>

		<div class="tutorial-section">
			<h3>Tutorial Menengah</h3>
			<div class="tutorial-grid">
				<TutorialCard
					title="Kondisi lan Percabangan"
					description="Belajar nggunakake yen lan liyane."
					duration="12 menit"
					level="menengah"
					slug="kondisi"
				/>
				<TutorialCard
					title="Looping lan Perulangan"
					description="Pelajari kanggo lan nganti kanggo perulangan."
					duration="15 menit"
					level="menengah"
					slug="looping"
				/>
				<TutorialCard
					title="Fungsi lan Modularitas"
					description="Membuat kode lebih rapi nganggo fungsi."
					duration="15 menit"
					level="menengah"
					slug="fungsi"
				/>
			</div>
		</div>

		<div class="tutorial-section">
			<h3>Tutorial Lanjut</h3>
			<div class="tutorial-grid">
				<TutorialCard
					title="Daptar lan Array"
					description="Manipulasi daptar lan operasi array."
					duration="20 menit"
					level="lanjut"
					slug="daptar"
				/>
				<TutorialCard
					title="File Handling"
					description="Maca lan nulis file ing JametLang."
					duration="18 menit"
					level="lanjut"
					slug="file"
					locked={true}
				/>
				<TutorialCard
					title="Project Akhir"
					description="Bangun project lengkap nganggo JametLang."
					duration="30 menit"
					level="lanjut"
					slug="project"
					locked={true}
				/>
			</div>
		</div>
	</div>
</div>

<style>
	.tutorial-page {
		padding: 3rem 0;
		background: var(--bg-primary, #FFF8E1);
		min-height: calc(100vh - 200px);
	}

	.tutorial-header {
		text-align: center;
		margin-bottom: 3rem;
	}

	.tutorial-header h1 {
		font-size: 2.5rem;
		color: var(--gold, #D4AF37);
		margin: 0 0 0.5rem 0;
	}

	.tutorial-header h2 {
		font-size: 2rem;
		color: var(--brown-wood, #5D4037);
		margin: 0 0 1rem 0;
	}

	.tutorial-header p {
		color: var(--text-secondary, #8D6E63);
		font-size: 1.125rem;
		margin: 0;
	}

	.tutorial-section {
		margin-bottom: 3rem;
	}

	.tutorial-section h3 {
		font-size: 1.5rem;
		color: var(--brown-wood, #5D4037);
		margin: 0 0 1.5rem 0;
		padding-bottom: 0.5rem;
		border-bottom: 2px solid var(--gold, #D4AF37);
		display: inline-block;
	}

	.tutorial-grid {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
		gap: 1.5rem;
	}

	@media (min-width: 768px) {
		.tutorial-grid {
			grid-template-columns: repeat(2, 1fr);
		}
	}

	@media (min-width: 1024px) {
		.tutorial-grid {
			grid-template-columns: repeat(3, 1fr);
		}
	}
</style>
