<script lang="ts">
	import CodeBlock from './CodeBlock.svelte';
	import Play from 'lucide-svelte/icons/play';
	import RotateCcw from 'lucide-svelte/icons/rotate-ccw';
	import Share from 'lucide-svelte/icons/share';
	import Download from 'lucide-svelte/icons/download';
	import AlertCircle from 'lucide-svelte/icons/alert-circle';

	const exampleCodes = {
		halo: `// Program Halo Dunia
tulis("Halo, Dunia!")
tulis("Sugeng rawuh ing JametLang!")`,
		variabel: `// Variabel ing JametLang
jeneng = "JametLang"
umur = 25
aktif = bolen

tulis("Jenengku: " + jeneng)
tulis("Umurku: " + umur)
tulis("Aktif: " + aktif)`,
		conto: `// Conto Looping
kanggo i saka 1 nganti 5 {
  tulis("Iterasi: " + i)
}

// Conto Kondisi
yen i > 3 {
  tulis("Angka gedhe saka 3")
} liyane {
  tulis("Angka cilik utawa pados karo 3")
}`
	};

	let code = $state(exampleCodes.halo);
	let output = $state<string[]>([]);
	let isRunning = $state(false);
	let selectedExample = $state('halo');

	function runCode() {
		isRunning = true;
		output = [];

		// Simulate code execution (replace with actual interpreter)
		setTimeout(() => {
			try {
				// Simple mock interpreter for demo
				const lines = code.split('\n');
				for (const line of lines) {
					const trimmed = line.trim();
					if (trimmed.startsWith('//') || !trimmed) continue;

					// Mock output for common commands
					if (trimmed.includes('tulis(')) {
						const match = trimmed.match(/tulis\("?(.*?)"?\)/);
						if (match) {
							let text = match[1]
								.replace(/\\n/g, '\n')
								.replace(/\+/g, ' ')
								.replace(/"/g, '');
							output.push(`> ${text}`);
						}
					}
				}

				if (output.length === 0) {
					output.push('// Program rampung tanpa output');
				}
			} catch (error) {
				output.push(`Error: ${error}`);
			}
			isRunning = false;
		}, 500);
	}

	function resetCode() {
		code = exampleCodes[selectedExample];
		output = [];
	}

	function loadExample(key: string) {
		selectedExample = key;
		code = exampleCodes[key];
		output = [];
	}

	async function shareCode() {
		const url = new URL(window.location.href);
		url.searchParams.set('code', btoa(code));
		await navigator.clipboard.writeText(url.toString());
		output.push('// URL wis disalin menyang clipboard!');
	}

	function downloadCode() {
		const blob = new Blob([code], { type: 'text/plain' });
		const url = URL.createObjectURL(blob);
		const a = document.createElement('a');
		a.href = url;
		a.download = 'jametlang-conto.jmt';
		a.click();
		URL.revokeObjectURL(url);
	}
</script>

<div class="playground">
	<div class="playground-header">
		<h2>
			<span class="hanacaraka">ꦥ꧀ꦭꦼꦪ꧀ꦒꦿꦺꦴꦤ꧀ꦢ꧀</span>
			Playground
		</h2>
		<div class="header-actions">
			<select bind:value={selectedExample} onchange={() => loadExample(selectedExample)} class="example-select">
				<option value="halo">Halo Dunia</option>
				<option value="variabel">Variabel</option>
				<option value="conto">Conto Looping</option>
			</select>
		</div>
	</div>

	<div class="playground-body">
		<div class="editor-section">
			<div class="section-header">
				<span>Kode</span>
				<div class="editor-actions">
					<button class="icon-btn" onclick={resetCode} title="Reset">
						<RotateCcw size={16} />
					</button>
					<button class="icon-btn" onclick={downloadCode} title="Download">
						<Download size={16} />
					</button>
					<button class="icon-btn" onclick={shareCode} title="Share">
						<Share size={16} />
					</button>
				</div>
			</div>
			<div class="code-input">
				<textarea
					bind:value={code}
					spellcheck="false"
					placeholder="Ketik kode JametLang ing kene..."
					class="editor-textarea"
				></textarea>
			</div>
			<button class="run-btn" onclick={runCode} disabled={isRunning}>
				{#if isRunning}
					<span class="spinner"></span>
					<span>Jalanake...</span>
				{:else}
					<Play size={18} />
					<span>Jalanake</span>
				{/if}
			</button>
		</div>

		<div class="output-section">
			<div class="section-header">
				<span>Output</span>
				<button class="icon-btn" onclick={() => (output = [])} title="Clear">
					<RotateCcw size={16} />
				</button>
			</div>
			<div class="output-console" class:empty={output.length === 0}>
				{#if output.length === 0}
					<div class="empty-state">
						<AlertCircle size={32} />
						<p>Pencet tombol "Jalanake" kanggo ndeleng output</p>
					</div>
				{:else}
					{#each output as line}
						<div class="output-line">{line}</div>
					{/each}
				{/if}
			</div>
		</div>
	</div>
</div>

<style>
	.playground {
		border: 1px solid var(--border-color, #A1887F);
		border-radius: var(--radius-xl, 16px);
		overflow: hidden;
		background: var(--bg-secondary, #FFFFFF);
		box-shadow: var(--shadow-lg, 0 10px 15px rgba(93, 64, 55, 0.2));
	}

	.playground-header {
		display: flex;
		justify-content: space-between;
		align-items: center;
		padding: 1rem 1.25rem;
		background: linear-gradient(135deg, #5D4037 0%, #8D6E63 100%);
		border-bottom: 3px solid #D4AF37;
		flex-wrap: wrap;
		gap: 1rem;
	}

	.playground-header h2 {
		margin: 0;
		color: #F5E6C8;
		font-size: 1.25rem;
		display: flex;
		align-items: center;
		gap: 0.5rem;
	}

	.header-actions {
		display: flex;
		gap: 0.75rem;
	}

	.example-select {
		padding: 0.5rem 0.75rem;
		border: 1px solid #D4AF37;
		border-radius: 6px;
		background: rgba(255, 255, 255, 0.1);
		color: #F5E6C8;
		font-size: 0.875rem;
		cursor: pointer;
	}

	.example-select option {
		background: #1A1A1A;
		color: #F5E6C8;
	}

	.playground-body {
		display: grid;
		grid-template-columns: 1fr;
		gap: 1px;
		background: var(--border-color, #A1887F);
	}

	@media (min-width: 768px) {
		.playground-body {
			grid-template-columns: 1fr 1fr;
		}
	}

	.editor-section,
	.output-section {
		background: var(--bg-primary, #FFF8E1);
		display: flex;
		flex-direction: column;
	}

	.section-header {
		display: flex;
		justify-content: space-between;
		align-items: center;
		padding: 0.75rem 1rem;
		background: rgba(93, 64, 55, 0.1);
		border-bottom: 1px solid var(--border-color, #A1887F);
	}

	.section-header span {
		font-weight: 600;
		color: var(--brown-wood, #5D4037);
		font-size: 0.875rem;
		text-transform: uppercase;
		letter-spacing: 0.05em;
	}

	.editor-actions {
		display: flex;
		gap: 0.25rem;
	}

	.icon-btn {
		display: flex;
		align-items: center;
		justify-content: center;
		width: 28px;
		height: 28px;
		background: transparent;
		border: none;
		color: var(--brown-wood, #5D4037);
		border-radius: 4px;
		cursor: pointer;
		transition: all 0.2s;
	}

	.icon-btn:hover {
		background: rgba(212, 175, 55, 0.2);
		color: var(--gold-dark, #B8860B);
	}

	.code-input {
		flex: 1;
		position: relative;
	}

	.editor-textarea {
		width: 100%;
		height: 100%;
		min-height: 300px;
		padding: 1rem;
		background: #1A1A1A;
		color: #F5E6C8;
		border: none;
		font-family: 'Fira Code', 'Monaco', 'Consolas', monospace;
		font-size: 0.875rem;
		line-height: 1.7;
		resize: none;
	}

	.editor-textarea:focus {
		outline: none;
	}

	.run-btn {
		display: flex;
		align-items: center;
		justify-content: center;
		gap: 0.5rem;
		padding: 0.75rem 1.5rem;
		background: linear-gradient(135deg, #D4AF37, #B8860B);
		border: none;
		border-top: 1px solid var(--border-color, #A1887F);
		color: #1A1A1A;
		font-weight: 600;
		font-size: 0.9375rem;
		cursor: pointer;
		transition: all 0.2s;
	}

	.run-btn:hover:not(:disabled) {
		background: linear-gradient(135deg, #FFC107, #D4AF37);
	}

	.run-btn:disabled {
		opacity: 0.7;
		cursor: not-allowed;
	}

	.spinner {
		width: 16px;
		height: 16px;
		border: 2px solid rgba(0, 0, 0, 0.3);
		border-top-color: #1A1A1A;
		border-radius: 50%;
		animation: spin 1s linear infinite;
	}

	@keyframes spin {
		to { transform: rotate(360deg); }
	}

	.output-console {
		flex: 1;
		padding: 1rem;
		background: #1A1A1A;
		color: #F5E6C8;
		font-family: 'Fira Code', 'Monaco', 'Consolas', monospace;
		font-size: 0.875rem;
		line-height: 1.7;
		overflow-y: auto;
		min-height: 300px;
	}

	.output-console.empty {
		display: flex;
		align-items: center;
		justify-content: center;
	}

	.output-line {
		margin-bottom: 0.25rem;
		white-space: pre-wrap;
		word-break: break-word;
	}

	.empty-state {
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 1rem;
		opacity: 0.5;
		text-align: center;
	}

	.empty-state p {
		margin: 0;
		font-size: 0.875rem;
	}
</style>
