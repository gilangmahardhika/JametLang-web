<script lang="ts">
	import { onMount } from 'svelte';
	import { bundledLanguages, bundledThemes, createHighlighter, type Highlighter } from 'shiki';
	import Copy from 'lucide-svelte/icons/copy';
	import Check from 'lucide-svelte/icons/check';

	interface Props {
		code: string;
		language?: string;
		title?: string;
		showLineNumbers?: boolean;
		editable?: boolean;
	}

	let { code = '', language = 'javascript', title, showLineNumbers = true, editable = false }: Props = $props();

	let highlightedCode = $state('');
	let highlighter: Highlighter | null = null;
	let copied = $state(false);
	let editorContent = $state(code);

	onMount(async () => {
		highlighter = await createHighlighter({
			themes: ['github-dark'],
			langs: ['javascript', 'typescript', 'python', 'bash']
		});

		updateHighlight();
	});

	function updateHighlight() {
		if (!highlighter) return;

		try {
			const html = highlighter.codeToHtml(editorContent, {
				lang: language as keyof typeof bundledLanguages,
				theme: 'github-dark'
			});
			// Extract just the code part from the full HTML output
			const match = html.match(/<code[^>]*>([\s\S]*)<\/code>/);
			highlightedCode = match ? match[1] : html;
		} catch (e) {
			// Fallback for unsupported languages
			highlightedCode = `<pre><code>${escapeHtml(editorContent)}</code></pre>`;
		}
	}

	function escapeHtml(text: string) {
		return text
			.replace(/&/g, '&amp;')
			.replace(/</g, '&lt;')
			.replace(/>/g, '&gt;')
			.replace(/"/g, '&quot;')
			.replace(/'/g, '&#039;');
	}

	async function copyToClipboard() {
		try {
			await navigator.clipboard.writeText(editorContent);
			copied = true;
			setTimeout(() => (copied = false), 2000);
		} catch (err) {
			console.error('Failed to copy:', err);
		}
	}

	function handleInput(e: Event) {
		if (editable) {
			const target = e.target as HTMLTextAreaElement;
			editorContent = target.value;
			updateHighlight();
		}
	}

	$effect(() => {
		if (highlighter) updateHighlight();
	});
</script>

<div class="code-block">
	{#if title}
		<div class="code-header">
			<span class="code-title">{title}</span>
			<button
				class="copy-btn"
				onclick={copyToClipboard}
				aria-label={copied ? 'Disalin!' : 'Salin kode'}
			>
				{#if copied}
					<Check size={16} />
					<span>Disalin!</span>
				{:else}
					<Copy size={16} />
					<span>Salin</span>
				{/if}
			</button>
		</div>
	{:else}
		<div class="code-header">
			<span class="code-language">{language}</span>
			<button
				class="copy-btn"
				onclick={copyToClipboard}
				aria-label={copied ? 'Disalin!' : 'Salin kode'}
			>
				{#if copied}
					<Check size={16} />
				{:else}
					<Copy size={16} />
				{/if}
			</button>
		</div>
	{/if}

	{#if editable}
		<div class="code-editor-wrapper">
			<textarea
				bind:value={editorContent}
				oninput={handleInput}
				class="code-editor"
				spellcheck="false"
			></textarea>
		</div>
	{:else}
		<div class="code-content">
			{@html highlightedCode}
		</div>
	{/if}
</div>

<style>
	.code-block {
		background: #1A1A1A;
		border-radius: 12px;
		overflow: hidden;
		box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
		border: 1px solid #8D6E63;
		margin: 1rem 0;
	}

	.code-header {
		display: flex;
		justify-content: space-between;
		align-items: center;
		padding: 0.75rem 1rem;
		background: linear-gradient(135deg, #5D4037 0%, #8D6E63 100%);
		border-bottom: 2px solid #D4AF37;
	}

	.code-title,
	.code-language {
		color: #F5E6C8;
		font-size: 0.8125rem;
		font-weight: 600;
		text-transform: uppercase;
		letter-spacing: 0.05em;
	}

	.copy-btn {
		display: flex;
		align-items: center;
		gap: 0.5rem;
		padding: 0.375rem 0.75rem;
		background: rgba(212, 175, 55, 0.2);
		border: 1px solid #D4AF37;
		border-radius: 6px;
		color: #F5E6C8;
		font-size: 0.8125rem;
		cursor: pointer;
		transition: all 0.2s;
	}

	.copy-btn:hover {
		background: rgba(212, 175, 55, 0.3);
	}

	.code-content {
		padding: 1rem;
		overflow-x: auto;
	}

	.code-content :global(pre) {
		margin: 0;
		font-family: 'Fira Code', 'Monaco', 'Consolas', monospace;
		font-size: 0.875rem;
		line-height: 1.7;
		color: #F5E6C8;
	}

	.code-content :global(code) {
		font-family: inherit;
	}

	/* Shiki syntax highlighting overrides */
	.code-content :global(.shiki) {
		background: transparent !important;
	}

	.code-editor-wrapper {
		position: relative;
		min-height: 200px;
	}

	.code-editor {
		width: 100%;
		min-height: 200px;
		padding: 1rem;
		background: #1A1A1A;
		border: none;
		color: #F5E6C8;
		font-family: 'Fira Code', 'Monaco', 'Consolas', monospace;
		font-size: 0.875rem;
		line-height: 1.7;
		resize: vertical;
	}

	.code-editor:focus {
		outline: none;
	}
</style>
