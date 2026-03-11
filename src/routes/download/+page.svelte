<script lang="ts">
	import Download from 'lucide-svelte/icons/download';
	import Terminal from 'lucide-svelte/icons/terminal';
	import Wrench from 'lucide-svelte/icons/wrench';
	import CodeBlock from '$lib/components/CodeBlock.svelte';
</script>

<svelte:head>
	<title>Download - JametLang</title>
</svelte:head>

<div class="download-page">
	<div class="container">
		<header class="page-header">
			<h1 class="hanacaraka">ꦢꦸꦮ꧀ꦭꦺꦴꦢ꧀</h1>
			<h2>Download JametLang</h2>
			<p>Mulai nggunakake JametLang ing komputer panjenengan</p>
		</header>

		<section class="install-methods">
			<h3>Cara Gawe (Build)</h3>

			<div class="method-card">
				<div class="method-header">
					<Wrench size={24} />
					<h4>Build saka Source</h4>
				</div>
				<p>Build JametLang nggunakake <code>make</code>:</p>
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
			</div>
		</section>

		<section class="install-methods">
			<h3>Cara Instalasi</h3>

			<div class="method-card">
				<div class="method-header">
					<Terminal size={24} />
					<h4>Otomatis (Automatic)</h4>
				</div>
				<p>Cara paling gampang install JametLang:</p>
				<CodeBlock
					code={`# Jalankan installer
sudo ./install.sh

# Utawa nggunakake make
sudo make install`}
					language="bash"
					title="Terminal"
				/>
			</div>

			<div class="method-card">
				<div class="method-header">
					<Wrench size={24} />
					<h4>Manual</h4>
				</div>
				<p>Build lan copy secara manual:</p>
				<CodeBlock
					code={`# Build
make cli

# Copy ke /usr/local/bin
sudo cp bin/jamet /usr/local/bin/
sudo chmod +x /usr/local/bin/jamet`}
					language="bash"
					title="Terminal"
				/>
			</div>

			<div class="method-card">
				<div class="method-header">
					<Download size={24} />
					<h4>Uninstall</h4>
				</div>
				<p>Kanggo nguninstall JametLang:</p>
				<CodeBlock
					code={`# Menggunakan script uninstall
sudo ./uninstall.sh

# Utawa nggunakake make
sudo make uninstall`}
					language="bash"
					title="Terminal"
				/>
			</div>
		</section>

		<section class="quick-start">
			<h3>Mulai Cepat</h3>
			<div class="steps">
				<div class="step">
					<div class="step-number">1</div>
					<div class="step-content">
						<h4>Buat File</h4>
						<p>Buat file baru nganggo ekstensi <code>.jmt</code>:</p>
						<CodeBlock
							code={`variabel pesan = "Halo, Dunia!";
nyerat(pesan);`}
							language="javascript"
							title="halo.jmt"
						/>
					</div>
				</div>

				<div class="step">
					<div class="step-number">2</div>
					<div class="step-content">
						<h4>Jalanke Program</h4>
						<p>Gunakake perintah <code>jamet</code>:</p>
						<CodeBlock code="jamet halo.jmt" language="bash" title="Terminal" />
					</div>
				</div>

				<div class="step">
					<div class="step-number">3</div>
					<div class="step-content">
						<h4>Mode REPL</h4>
						<p>Mlebet mode interaktif:</p>
						<CodeBlock code="jamet" language="bash" title="Terminal" />
					</div>
				</div>

				<div class="step">
					<div class="step-number">4</div>
					<div class="step-content">
						<h4>Bantuan & Versi</h4>
						<p>Tampilake bantuan lan versi:</p>
						<CodeBlock code={`jamet --help
jamet --version`} language="bash" title="Terminal" />
					</div>
				</div>
			</div>
		</section>

		<section class="requirements">
			<h3>Struktur Project</h3>
			<CodeBlock
				code={`JametLang/
├── include/
│   ├── jamet_types.h   # Jinis data dhasar
│   ├── lexer.h         # Lexer/Tokenizer
│   └── repl.h          # REPL header
├── src/
│   ├── jamet_types.c   # Implementasi jinis data
│   ├── lexer.c         # Implementasi lexer
│   ├── repl.c          # Implementasi REPL
│   ├── cli.c           # CLI entry point
│   └── main.c          # Demo program
├── examples/
│   └── halo.jmt        # Conto program
├── bin/                # Executable
├── build/              # Object files
├── install.sh          # Installer script
├── uninstall.sh        # Uninstaller script
├── Makefile
└── README.md`}
				language="bash"
				title="Project Structure"
			/>
		</section>
	</div>
</div>

<style>
	.download-page {
		padding: 2rem 0 3rem;
		background: var(--bg-primary, #FFF8E1);
		min-height: calc(100vh - 200px);
	}

	.page-header {
		text-align: center;
		margin-bottom: 3rem;
	}

	.page-header h1 {
		font-size: 2.5rem;
		color: var(--gold, #D4AF37);
		margin: 0 0 0.5rem 0;
	}

	.page-header h2 {
		font-size: 2rem;
		color: var(--brown-wood, #5D4037);
		margin: 0 0 0.5rem 0;
	}

	.page-header p {
		color: var(--text-secondary, #8D6E63);
		font-size: 1.125rem;
		margin: 0;
	}

	.install-methods h3,
	.quick-start h3,
	.requirements h3 {
		font-size: 1.5rem;
		color: var(--brown-wood, #5D4037);
		margin: 0 0 1.5rem 0;
		text-align: center;
	}

	.method-card {
		background: var(--bg-secondary, #FFFFFF);
		border: 1px solid var(--border-color, #A1887F);
		border-radius: var(--radius-lg, 12px);
		padding: 2rem;
		margin-bottom: 2rem;
	}

	.method-header {
		display: flex;
		align-items: center;
		gap: 1rem;
		margin-bottom: 1rem;
	}

	.method-header h4 {
		font-size: 1.25rem;
		color: var(--brown-wood, #5D4037);
		margin: 0;
	}

	.method-header :global(svg) {
		color: var(--gold, #D4AF37);
	}

	.method-card p {
		color: var(--text-secondary, #8D6E63);
		margin-bottom: 1rem;
	}

	.method-card code {
		background: var(--brown-wood, #5D4037);
		color: var(--gold, #D4AF37);
		padding: 0.125rem 0.5rem;
		border-radius: 4px;
		font-family: 'Fira Code', monospace;
		font-size: 0.875rem;
	}

	.steps {
		display: grid;
		gap: 2rem;
	}

	.step {
		display: grid;
		grid-template-columns: auto 1fr;
		gap: 1.5rem;
	}

	.step-number {
		width: 48px;
		height: 48px;
		display: flex;
		align-items: center;
		justify-content: center;
		background: linear-gradient(135deg, var(--gold, #D4AF37), var(--gold-dark, #B8860B));
		color: var(--black, #1A1A1A);
		font-size: 1.5rem;
		font-weight: 700;
		border-radius: 50%;
	}

	.step-content h4 {
		font-size: 1.125rem;
		color: var(--brown-wood, #5D4037);
		margin: 0 0 0.5rem 0;
	}

	.step-content p {
		color: var(--text-secondary, #8D6E63);
		margin-bottom: 1rem;
	}

	.step-content code {
		background: var(--brown-wood, #5D4037);
		color: var(--gold, #D4AF37);
		padding: 0.125rem 0.5rem;
		border-radius: 4px;
		font-family: 'Fira Code', monospace;
	}

</style>
