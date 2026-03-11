<script lang="ts">
	import { page } from '$app/stores';
	import { onMount } from 'svelte';
	import ChevronRight from 'lucide-svelte/icons/chevron-right';
	import FileText from 'lucide-svelte/icons/file-text';
	import Book from 'lucide-svelte/icons/book';
	import Code from 'lucide-svelte/icons/code';
	import Terminal from 'lucide-svelte/icons/terminal';

	let isOpenState = $state(true);
	let navEl: HTMLElement;

	const docSections = [
		{
			title: 'Pengenalan',
			icon: FileText,
			items: [
				{ href: '/dokumentasi', label: 'Tentang JametLang' },
				{ href: '/dokumentasi#instalasi', label: 'Instalasi' },
				{ href: '/dokumentasi#cli', label: 'CLI / REPL' }
			]
		},
		{
			title: 'Jinis Data',
			icon: Code,
			items: [
				{ href: '/dokumentasi/jenis-data#integer', label: 'Integer' },
				{ href: '/dokumentasi/jenis-data#float', label: 'Float' },
				{ href: '/dokumentasi/jenis-data#string', label: 'String' },
				{ href: '/dokumentasi/jenis-data#boolean', label: 'Boolean' },
				{ href: '/dokumentasi/jenis-data#array', label: 'Array' },
				{ href: '/dokumentasi/jenis-data#kosong', label: 'Kosong' }
			]
		},
		{
			title: 'Sintaks',
			icon: Book,
			items: [
				{ href: '/dokumentasi/sintaks#tembung', label: 'Tembung Kunci' },
				{ href: '/dokumentasi/sintaks#operator', label: 'Operator' },
				{ href: '/dokumentasi/sintaks#variabel', label: 'Variabel' },
				{ href: '/dokumentasi/sintaks#fungsi', label: 'Fungsi' },
				{ href: '/dokumentasi/sintaks#kondisi', label: 'Kondisi' },
				{ href: '/dokumentasi/sintaks#looping', label: 'Looping' }
			]
		},
		{
			title: 'Conto',
			icon: Terminal,
			items: [
				{ href: '/dokumentasi/conto#halo', label: 'Halo Dunia' },
				{ href: '/dokumentasi/conto#dasar', label: 'Conto Dasar' },
				{ href: '/dokumentasi/conto#lanjut', label: 'Conto Lanjut' }
			]
		}
	];

	function isActive(href: string): boolean {
		return $page.url.pathname === href || $page.url.pathname + $page.url.hash === href;
	}

	function handleClickOutside(e: MouseEvent) {
		if (isOpenState && navEl && !navEl.contains(e.target as Node)) {
			isOpenState = false;
		}
	}

	onMount(() => {
		document.addEventListener('click', handleClickOutside);
		return () => document.removeEventListener('click', handleClickOutside);
	});
</script>

<aside class="doc-nav" class:collapsed={!isOpenState} bind:this={navEl}>
	<button
		class="toggle-btn"
		onclick={(e: MouseEvent) => { e.stopPropagation(); isOpenState = !isOpenState; }}
		aria-label="Toggle navigasi"
	>
		<span class="chevron-icon" class:rotated={isOpenState}>
			<ChevronRight size={20} />
		</span>
	</button>

	{#if isOpenState}
		<nav class="nav-content">
			<div class="doc-nav-header">
				<h3>Dokumentasi</h3>
			</div>

			{#each docSections as section}
				{@const Icon = section.icon}
				<div class="nav-section">
					<div class="nav-section-title">
						<Icon size={16} />
						<span>{section.title}</span>
					</div>
					<ul>
						{#each section.items as item}
							<li>
								<a href={item.href} class:active={isActive(item.href)}>
									{item.label}
								</a>
							</li>
						{/each}
					</ul>
				</div>
			{/each}
		</nav>
	{/if}
</aside>

<style>
	.doc-nav {
		position: sticky;
		top: 80px;
		height: fit-content;
		background: var(--bg-secondary, #FFFFFF);
		border: 1px solid var(--border-color, #A1887F);
		border-radius: var(--radius-lg, 12px);
		overflow: hidden;
		transition: all 0.3s ease;
		width: 280px;
		min-width: 280px;
	}

	.doc-nav.collapsed {
		width: 48px;
		min-width: 48px;
	}

	.toggle-btn {
		position: absolute;
		top: 0.5rem;
		right: 0.5rem;
		background: var(--bg-accent, #5D4037);
		border: none;
		color: var(--cream, #FFF8E1);
		width: 32px;
		height: 32px;
		border-radius: 50%;
		display: flex;
		align-items: center;
		justify-content: center;
		cursor: pointer;
		transition: all 0.2s;
		z-index: 10;
	}

	.toggle-btn:hover {
		background: var(--gold, #D4AF37);
		color: var(--black, #1A1A1A);
	}

	.chevron-icon {
		display: flex;
		align-items: center;
		justify-content: center;
		transition: transform 0.3s ease;
	}

	.chevron-icon.rotated {
		transform: rotate(90deg);
	}

	.nav-content {
		padding: 1rem;
	}

	.doc-nav-header {
		padding-bottom: 1rem;
		margin-bottom: 1rem;
		border-bottom: 2px solid var(--gold, #D4AF37);
	}

	.doc-nav-header h3 {
		margin: 0;
		color: var(--brown-wood, #5D4037);
		font-size: 1.125rem;
	}

	.nav-section {
		margin-bottom: 1.5rem;
	}

	.nav-section:last-child {
		margin-bottom: 0;
	}

	.nav-section-title {
		display: flex;
		align-items: center;
		gap: 0.5rem;
		font-weight: 600;
		color: var(--gold-dark, #B8860B);
		margin-bottom: 0.5rem;
		font-size: 0.875rem;
		text-transform: uppercase;
		letter-spacing: 0.05em;
	}

	.nav-section ul {
		list-style: none;
		padding: 0;
		margin: 0;
	}

	.nav-section li {
		margin-bottom: 0.25rem;
	}

	.nav-section a {
		display: block;
		padding: 0.5rem 0.75rem;
		color: var(--text-secondary, #8D6E63);
		text-decoration: none;
		border-radius: 6px;
		font-size: 0.875rem;
		transition: all 0.2s;
		margin-left: 1.5rem;
	}

	.nav-section a:hover {
		background: rgba(212, 175, 55, 0.1);
		color: var(--brown-wood, #5D4037);
	}

	.nav-section a.active {
		background: var(--gold, #D4AF37);
		color: var(--black, #1A1A1A);
		font-weight: 500;
	}

	@media (max-width: 1024px) {
		.doc-nav {
			position: relative;
			top: 0;
			width: 100%;
			min-width: unset;
			max-width: 100%;
		}

		.doc-nav.collapsed {
			width: 48px;
			min-width: 48px;
		}
	}
</style>
