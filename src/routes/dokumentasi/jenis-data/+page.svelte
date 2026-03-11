<script lang="ts">
	import DocNavigation from '$lib/components/DocNavigation.svelte';
	import CodeBlock from '$lib/components/CodeBlock.svelte';
</script>

<svelte:head>
	<title>Jinis Data - JametLang</title>
</svelte:head>

<div class="docs-page">
	<div class="container docs-container">
		<DocNavigation />

		<main class="docs-content">
			<h1>Jinis Data (Data Types)</h1>

			<div class="table-wrapper">
				<table>
					<thead>
						<tr><th>JametLang</th><th>Keterangan</th></tr>
					</thead>
					<tbody>
						<tr><td><code>integer</code></td><td>Nomor bulat (whole numbers)</td></tr>
						<tr><td><code>float</code></td><td>Nomor desimal (decimal numbers)</td></tr>
						<tr><td><code>string</code></td><td>Teks (text)</td></tr>
						<tr><td><code>boolean</code></td><td>Bener/Salah (True/False)</td></tr>
						<tr><td><code>array</code></td><td>Kumpulan data (collection)</td></tr>
						<tr><td><code>kosong</code></td><td>Null/None value</td></tr>
					</tbody>
				</table>
			</div>

			<section id="integer">
				<h2>Integer</h2>
				<p>Nomor bulat (whole numbers). Digunakan kanggo nilai numerik tanpa desimal.</p>
				<CodeBlock
					code={`variabel umur = 25;
variabel taun = 2024;
variabel negatif = -10;

variabel hasil = 10 + 5;
nyerat(hasil);  // 15`}
					language="javascript"
					title="integer.jmt"
				/>
			</section>

			<section id="float">
				<h2>Float</h2>
				<p>Nomor desimal (decimal numbers). Digunakan kanggo nilai numerik karo desimal.</p>
				<CodeBlock
					code={`variabel tinggi = 170.5;
variabel berat = 65.3;
variabel pi = 3.14159;

variabel luas = pi * 7 * 7;
nyerat(luas);`}
					language="javascript"
					title="float.jmt"
				/>
			</section>

			<section id="string">
				<h2>String</h2>
				<p>Teks (text). Ditulis nganggo tanda petik.</p>
				<CodeBlock
					code={`variabel jeneng = "Budi";
variabel salam = "Sugeng rawuh";

// Gabungan teks
variabel pesan = "Halo, " + jeneng;
nyerat(pesan);  // Halo, Budi

nyerat("Nomere: " + 42);`}
					language="javascript"
					title="string.jmt"
				/>
			</section>

			<section id="boolean">
				<h2>Boolean</h2>
				<p>Bener/Salah (True/False).</p>
				<CodeBlock
					code={`variabel aktif = bener;
variabel selesai = salah;

// Boolean saka perbandingan
variabel lebih_besar = 10 > 5;   // bener
variabel sama = 5 == 5;          // bener
variabel beda = 10 != 5;         // bener`}
					language="javascript"
					title="boolean.jmt"
				/>
			</section>

			<section id="array">
				<h2>Array</h2>
				<p>Kumpulan data (collection). Bisa nyimpen macem-macem jinis data.</p>
				<CodeBlock
					code={`// Daptar angka
variabel angka = [1, 2, 3, 4, 5];

// Daptar teks
variabel jeneng = ["Budi", "Siti", "Asep"];

// Akses elemen
nyerat(jeneng[0]);  // Budi

// Daptar campuran
variabel campuran = [1, "dua", bener, 3.14];`}
					language="javascript"
					title="array.jmt"
				/>
			</section>

			<section id="kosong">
				<h2>Kosong</h2>
				<p>Null/None value. Nunjukake variabel sing ora duwe nilai.</p>
				<CodeBlock
					code={`variabel data = kosong;
nyerat(data);  // kosong`}
					language="javascript"
					title="kosong.jmt"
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
		margin: 0 0 2rem 0;
		padding-bottom: 1rem;
		border-bottom: 3px solid var(--gold, #D4AF37);
	}

	.docs-content h2 {
		font-size: 1.75rem;
		color: var(--brown-wood, #5D4037);
		margin: 2.5rem 0 1rem 0;
	}

	.docs-content p {
		line-height: 1.8;
		color: var(--text-secondary, #8D6E63);
		margin-bottom: 1rem;
	}

	.table-wrapper {
		overflow-x: auto;
		margin: 1rem 0 2rem;
	}

	table {
		width: 100%;
		border-collapse: collapse;
		border: 1px solid var(--border-color, #A1887F);
		border-radius: 8px;
		overflow: hidden;
	}

	th {
		background: var(--brown-wood, #5D4037);
		color: var(--gold, #D4AF37);
		padding: 0.75rem 1rem;
		text-align: left;
		font-weight: 600;
	}

	td {
		padding: 0.625rem 1rem;
		border-top: 1px solid var(--border-color, #A1887F);
		color: var(--text-secondary, #8D6E63);
	}

	td code {
		background: rgba(93, 64, 55, 0.1);
		color: var(--brown-wood, #5D4037);
		padding: 0.125rem 0.5rem;
		border-radius: 4px;
		font-family: 'Fira Code', monospace;
	}

	@media (max-width: 1024px) {
		.docs-container {
			flex-direction: column;
		}
	}
</style>
