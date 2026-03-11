<script lang="ts">
	import DocNavigation from '$lib/components/DocNavigation.svelte';
	import CodeBlock from '$lib/components/CodeBlock.svelte';
</script>

<svelte:head>
	<title>Conto - JametLang</title>
</svelte:head>

<div class="docs-page">
	<div class="container docs-container">
		<DocNavigation />

		<main class="docs-content">
			<h1>Conto Program</h1>
			<p>Beberapa conto penggunaan JametLang:</p>

			<section id="halo">
				<h2>Halo Dunia</h2>
				<p>File: <code>examples/halo.jmt</code></p>
				<CodeBlock
					code={`/* Conto Program JametLang - Halo Dunia */

variabel pesan = "Halo, Dunia!";
nyerat(pesan);

variabel angka = 42;
nyerat("Nomere: " + angka);

/* Ngitung */
variabel hasil = 10 + 5;
nyerat("10 + 5 = " + hasil);

/* Kondisi */
nek (hasil > 10) {
    nyerat("Hasile luwih gede saka 10");
}

/* Loop */
kanggo (variabel i = 0; i < 5; i = i + 1) {
    nyerat("Iterasi: " + i);
}`}
					language="javascript"
					title="halo.jmt"
				/>

				<p>Jalankan:</p>
				<CodeBlock
					code="jamet examples/halo.jmt"
					language="bash"
					title="Terminal"
				/>
			</section>

			<section id="dasar">
				<h2>Conto Dasar</h2>

				<h3>Kalkulator Sederhana</h3>
				<CodeBlock
					code={`/* Kalkulator Sederhana */
variabel a = 10;
variabel b = 5;

nyerat("A = " + a);
nyerat("B = " + b);
nyerat("---");
nyerat("A + B = " + (a + b));
nyerat("A - B = " + (a - b));
nyerat("A * B = " + (a * b));
nyerat("A / B = " + (a / b));`}
					language="javascript"
					title="kalkulator.jmt"
				/>

				<h3>Menghitung Luas</h3>
				<CodeBlock
					code={`/* Menghitung Luas Persegi Panjang */
variabel panjang = 15;
variabel lebar = 8;

variabel luas = panjang * lebar;
nyerat("Luas persegi panjang: " + luas);

/* Menghitung Luas Lingkaran */
variabel jari_jari = 7;
variabel pi = 3.14159;
variabel luas_lingkaran = pi * jari_jari * jari_jari;
nyerat("Luas lingkaran: " + luas_lingkaran);`}
					language="javascript"
					title="luas.jmt"
				/>
			</section>

			<section id="lanjut">
				<h2>Conto Lanjut</h2>

				<h3>Faktorial</h3>
				<CodeBlock
					code={`/* Menghitung Faktorial */
fungsi faktorial(n) {
    nek (n <= 1) {
        balekno 1;
    } kajaba {
        balekno n * faktorial(n - 1);
    }
}

variabel angka = 5;
variabel hasil = faktorial(angka);
nyerat("Faktorial dari " + angka + " adalah " + hasil);`}
					language="javascript"
					title="faktorial.jmt"
				/>

				<h3>Menentukan Tahun Kabisat</h3>
				<CodeBlock
					code={`/* Cek Tahun Kabisat */
fungsi kabisat(tahun) {
    nek (tahun % 400 == 0) {
        balekno bener;
    } kajaba nek (tahun % 100 == 0) {
        balekno salah;
    } kajaba nek (tahun % 4 == 0) {
        balekno bener;
    } kajaba {
        balekno salah;
    }
}

/* Conto penggunaan */
variabel tahun_list = [2000, 1900, 2024, 2023];
kanggo (variabel i = 0; i < 4; i = i + 1) {
    nek (kabisat(tahun_list[i])) {
        nyerat(tahun_list[i] + " adalah tahun kabisat");
    } kajaba {
        nyerat(tahun_list[i] + " bukan tahun kabisat");
    }
}`}
					language="javascript"
					title="kabisat.jmt"
				/>
			</section>
		</main>
	</div>
</div>

<style>
	.docs-page {
		padding: 2rem 0;
		background: var(--bg-primary, #FFF8E1);
		min-height: calc(100vh - 200px);
	}

	.docs-container {
		display: flex;
		gap: 2rem;
		max-width: 1200px;
		margin: 0 auto;
		padding: 0 1rem;
	}

	.docs-content {
		background: var(--bg-secondary, #FFFFFF);
		border: 1px solid var(--border-color, #A1887F);
		border-radius: var(--radius-lg, 12px);
		padding: 2rem;
		flex: 1;
		min-width: 0;
	}

	.docs-content h1 {
		font-size: 2.5rem;
		color: var(--brown-wood, #5D4037);
		margin: 0 0 1rem 0;
		padding-bottom: 1rem;
		border-bottom: 3px solid var(--gold, #D4AF37);
	}

	.docs-content h2 {
		font-size: 1.75rem;
		color: var(--brown-wood, #5D4037);
		margin: 2.5rem 0 1rem 0;
	}

	.docs-content h3 {
		font-size: 1.25rem;
		color: var(--brown-light, #8D6E63);
		margin: 1.5rem 0 0.75rem 0;
	}

	.docs-content p {
		line-height: 1.8;
		color: var(--text-secondary, #8D6E63);
		margin-bottom: 1rem;
	}

	.docs-content code {
		background: var(--brown-wood, #5D4037);
		color: var(--gold, #D4AF37);
		padding: 0.125rem 0.5rem;
		border-radius: 4px;
		font-family: 'Fira Code', monospace;
		font-size: 0.875rem;
	}

	@media (max-width: 1024px) {
		.docs-container {
			flex-direction: column;
		}
	}
</style>
