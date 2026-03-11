<script lang="ts">
	import DocNavigation from '$lib/components/DocNavigation.svelte';
	import CodeBlock from '$lib/components/CodeBlock.svelte';
</script>

<svelte:head>
	<title>Dokumentasi - JametLang</title>
</svelte:head>

<div class="docs-page">
	<div class="container docs-container">
		<DocNavigation />

		<main class="docs-content">
			<h1>Dokumentasi JametLang</h1>

			<section id="pengenalan">
				<h2>Pengenalan</h2>
				<p>
					JametLang is a programming language that uses Bahasa Jawa (Javanese language) syntax.
					Created as a fun and educational project to preserve and promote the use of traditional
					Indonesian language in programming.
				</p>
				<p>
					Tembung "Jamet" asale seka gabungan "Jawa" lan "Met" (saka "method" ing pemrograman).
					JametLang miwil taun 2026.
				</p>
			</section>

			<section id="instalasi">
				<h2>Cara Instalasi</h2>

				<h3>Build</h3>
				<p>Build JametLang saka source code:</p>
				<CodeBlock
					code={`# Build CLI dan Demo
make

# Build CLI only
make cli

# Build Demo only
make demo`}
					language="bash"
					title="Terminal"
				/>

				<h3>Instalasi Otomatis</h3>
				<CodeBlock
					code={`# Jalankan installer
sudo ./install.sh

# Utawa nggunakake make
sudo make install`}
					language="bash"
					title="Terminal"
				/>

				<h3>Instalasi Manual</h3>
				<CodeBlock
					code={`# Build
make cli

# Copy ke /usr/local/bin
sudo cp bin/jamet /usr/local/bin/
sudo chmod +x /usr/local/bin/jamet`}
					language="bash"
					title="Terminal"
				/>

				<h3>Uninstall</h3>
				<CodeBlock
					code={`# Menggunakan script uninstall
sudo ./uninstall.sh

# Utawa nggunakake make
sudo make uninstall`}
					language="bash"
					title="Terminal"
				/>
			</section>

			<section id="cli">
				<h2>CLI / REPL</h2>
				<p>Setelah instalasi, jalankan <code>jamet</code> saka terminal:</p>
				<CodeBlock
					code={`# Mlebet mode REPL
jamet

# Jalankan file
jamet file.jmt

# Tampilkan bantuan
jamet --help

# Tampilkan versi
jamet --version`}
					language="bash"
					title="Terminal"
				/>

				<h3>REPL Commands</h3>
				<p>Ing mode REPL, sampeyan bisa nggunakake perintah khusus:</p>
				<div class="table-wrapper">
					<table>
						<thead>
							<tr><th>Perintah</th><th>Keterangan</th></tr>
						</thead>
						<tbody>
							<tr><td><code>.tulung</code></td><td>Nampilake bantuan</td></tr>
							<tr><td><code>.metu</code></td><td>Metu saka REPL</td></tr>
							<tr><td><code>.busak</code></td><td>Bersihna layar</td></tr>
							<tr><td><code>.tokens</code></td><td>Mode token debug</td></tr>
						</tbody>
					</table>
				</div>

				<h3>Conto REPL Session</h3>
				<CodeBlock
					code={`$ jamet
    _    _    __  __ _____ _____
   | |  / \\  |  \\/  | ____|_   _|
_  | | / _ \\ | |\\/| |  _|   | |
| |_| |/ ___ \\| |  | | |___  | |
\\___//_/   \\_\\_|  |_|_____| |_|

    Bahasa Pemrograman Basa Jawa

  Ketik '.tulung' kanggo bantuan
  Ketik '.metu' utawa tekan Ctrl-D kanggo metu

jamet> variabel x = 10
=> x = 10

jamet> x + 5
=> 15

jamet> nyerat("Halo");
Halo

jamet> .metu
Matur nuwun! Sampun jumpa!`}
					language="bash"
					title="REPL Session"
				/>
			</section>

			<section id="status">
				<h2>Status Saiki</h2>
				<ul class="status-list">
					<li class="done">Jinis Data Dhasar (Basic Data Types)</li>
					<li class="done">Lexer/Tokenizer</li>
					<li class="done">CLI / REPL</li>
					<li class="done">Installer</li>
					<li class="wip">Parser (AST)</li>
					<li class="wip">Interpreter</li>
					<li class="wip">Standard Library</li>
				</ul>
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

	.docs-content section {
		margin-bottom: 2rem;
	}

	.table-wrapper {
		overflow-x: auto;
		margin: 1rem 0;
	}

	table {
		width: 100%;
		border-collapse: collapse;
		background: var(--bg-secondary, #FFFFFF);
		border-radius: 8px;
		overflow: hidden;
		border: 1px solid var(--border-color, #A1887F);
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
		padding: 0.625rem 1rem;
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

	.status-list {
		list-style: none;
		padding: 0;
		margin: 1rem 0;
	}

	.status-list li {
		padding: 0.5rem 0 0.5rem 2rem;
		position: relative;
		color: var(--text-secondary, #8D6E63);
	}

	.status-list li.done::before {
		content: '\2705';
		position: absolute;
		left: 0;
	}

	.status-list li.wip::before {
		content: '\23F3';
		position: absolute;
		left: 0;
	}

	@media (max-width: 1024px) {
		.docs-container {
			flex-direction: column;
		}
	}
</style>
