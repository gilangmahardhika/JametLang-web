<script lang="ts">
	import DocNavigation from '$lib/components/DocNavigation.svelte';
	import CodeBlock from '$lib/components/CodeBlock.svelte';
</script>

<svelte:head>
	<title>Sintaks - JametLang</title>
</svelte:head>

<div class="docs-page">
	<div class="container docs-container">
		<DocNavigation />

		<main class="docs-content">
			<h1>Sintaks</h1>

			<section id="tembung">
				<h2>Tembung Kunci (Keywords)</h2>
				<p>Tembung kunci sing digunakan ing JametLang:</p>

				<div class="table-wrapper">
					<table>
						<thead>
							<tr><th>Bahasa Jawa</th><th>English</th><th>Keterangan</th></tr>
						</thead>
						<tbody>
							<tr><td><code>nek</code></td><td>if</td><td>Kanggo kondisi</td></tr>
							<tr><td><code>kajaba</code></td><td>else</td><td>Alternatif kondisi</td></tr>
							<tr><td><code>kanggo</code></td><td>for</td><td>Loop</td></tr>
							<tr><td><code>sawise</code></td><td>while</td><td>Loop kondisi</td></tr>
							<tr><td><code>balekno</code></td><td>return</td><td>Mbalekno nilai</td></tr>
							<tr><td><code>nyerat</code></td><td>write/print</td><td>Nampilake output</td></tr>
							<tr><td><code>moco</code></td><td>read/input</td><td>Maca input</td></tr>
							<tr><td><code>fungsi</code></td><td>function</td><td>Fungsi</td></tr>
							<tr><td><code>variabel</code></td><td>var/let</td><td>Variabel</td></tr>
							<tr><td><code>bener</code></td><td>true</td><td>True</td></tr>
							<tr><td><code>salah</code></td><td>false</td><td>False</td></tr>
							<tr><td><code>kosong</code></td><td>null</td><td>Null value</td></tr>
							<tr><td><code>pegat</code></td><td>break</td><td>Pegat loop</td></tr>
							<tr><td><code>terusake</code></td><td>continue</td><td>Terusake loop</td></tr>
							<tr><td><code>lan</code></td><td>and</td><td>Logika AND</td></tr>
							<tr><td><code>utawa</code></td><td>or</td><td>Logika OR</td></tr>
							<tr><td><code>ora</code></td><td>not</td><td>Logika NOT</td></tr>
							<tr><td><code>kelas</code></td><td>class</td><td>Kelas</td></tr>
							<tr><td><code>anyar</code></td><td>new</td><td>Anyar object</td></tr>
							<tr><td><code>piwulang</code></td><td>extends</td><td>Pewarisan</td></tr>
						</tbody>
					</table>
				</div>
			</section>

			<section id="operator">
				<h2>Operator</h2>

				<div class="table-wrapper">
					<table>
						<thead>
							<tr><th>Operator</th><th>Keterangan</th></tr>
						</thead>
						<tbody>
							<tr><td><code>+</code></td><td>Tambah (plus)</td></tr>
							<tr><td><code>-</code></td><td>Kurang (minus)</td></tr>
							<tr><td><code>*</code></td><td>Kali (multiply)</td></tr>
							<tr><td><code>/</code></td><td>Bagi (divide)</td></tr>
							<tr><td><code>%</code></td><td>Modulo</td></tr>
							<tr><td><code>==</code></td><td>Samadengan (equal)</td></tr>
							<tr><td><code>!=</code></td><td>Beda (not equal)</td></tr>
							<tr><td><code>&gt;</code></td><td>Lebih besik (greater than)</td></tr>
							<tr><td><code>&lt;</code></td><td>Lebih ciyut (less than)</td></tr>
							<tr><td><code>+=</code></td><td>Plus sama (add assign)</td></tr>
							<tr><td><code>-=</code></td><td>Minus sama (sub assign)</td></tr>
						</tbody>
					</table>
				</div>

				<CodeBlock
					code={`// Operator Aritmatika
variabel a = 10 + 5;    // 15 (tambah)
variabel b = 10 - 3;    // 7  (kurang)
variabel c = 10 * 2;    // 20 (kali)
variabel d = 10 / 2;    // 5  (bagi)
variabel e = 10 % 3;    // 1  (modulo)

// Operator Perbandingan
variabel sama = (10 == 10);    // bener
variabel beda = (10 != 5);     // bener

// Operator Logika
variabel x = bener lan bener;     // bener
variabel y = bener utawa salah;   // bener
variabel z = ora bener;           // salah`}
					language="javascript"
					title="operator.jmt"
				/>
			</section>

			<section id="variabel">
				<h2>Variabel</h2>
				<p>Variabel ing JametLang nggunakake keyword <code>variabel</code>.</p>
				<CodeBlock
					code={`variabel pesan = "Halo, Dunia!";
nyerat(pesan);

variabel angka = 42;
nyerat("Nomere: " + angka);

variabel hasil = 10 + 5;
nyerat("10 + 5 = " + hasil);`}
					language="javascript"
					title="variabel.jmt"
				/>
			</section>

			<section id="fungsi">
				<h2>Fungsi</h2>
				<p>Fungsi didefinisikan nganggo keyword <code>fungsi</code> lan mbalekno nilai karo <code>balekno</code>.</p>
				<CodeBlock
					code={`fungsi sapa(jeneng) {
    nyerat("Halo, " + jeneng);
    balekno "Sugeng rawuh";
}

variabel hasil = sapa("Budi");`}
					language="javascript"
					title="fungsi.jmt"
				/>
			</section>

			<section id="kondisi">
				<h2>Kondisi</h2>
				<p>Nggunakake <code>nek</code> lan <code>kajaba</code> kanggo percabangan:</p>
				<CodeBlock
					code={`/* Kondisi */
nek (hasil > 10) {
    nyerat("Hasile luwih gede saka 10");
}

/* Kondisi karo kajaba */
nek (umur >= 18) {
    nyerat("Wis diwasa");
} kajaba {
    nyerat("Masih enom");
}`}
					language="javascript"
					title="kondisi.jmt"
				/>
			</section>

			<section id="looping">
				<h2>Looping</h2>
				<p>Nggunakake <code>kanggo</code> lan <code>sawise</code> kanggo perulangan:</p>
				<CodeBlock
					code={`/* Loop */
kanggo (variabel i = 0; i < 5; i = i + 1) {
    nyerat("Iterasi: " + i);
}`}
					language="javascript"
					title="looping.jmt"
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

	.docs-content code {
		background: var(--brown-wood, #5D4037);
		color: var(--gold, #D4AF37);
		padding: 0.125rem 0.5rem;
		border-radius: 4px;
		font-family: 'Fira Code', monospace;
		font-size: 0.875rem;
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
		font-size: 0.875rem;
	}

	td {
		padding: 0.5rem 1rem;
		border-top: 1px solid var(--border-color, #A1887F);
		color: var(--text-secondary, #8D6E63);
		font-size: 0.875rem;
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
