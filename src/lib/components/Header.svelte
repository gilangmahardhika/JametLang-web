<script lang="ts">
	import { page } from '$app/stores';
	import { onMount } from 'svelte';
	import Menu from 'lucide-svelte/icons/menu';
	import X from 'lucide-svelte/icons/x';
	import ChevronDown from 'lucide-svelte/icons/chevron-down';

	let mobileMenuOpen = $state(false);
	let docsOpen = $state(false);
	let tutorialsOpen = $state(false);
	let headerEl: HTMLElement;

	const navItems = [
		{ name: 'Beranda', href: '/' },
		{ name: 'Dokumentasi', href: '/dokumentasi', dropdown: true },
		{ name: 'Tutorial', href: '/tutorial', dropdown: true },
		{ name: 'Playground', href: '/playground' },
		{ name: 'Download', href: '/download' }
	];

	function toggleMobileMenu() {
		mobileMenuOpen = !mobileMenuOpen;
	}

	function closeMobileMenu() {
		mobileMenuOpen = false;
	}

	function closeAllDropdowns() {
		docsOpen = false;
		tutorialsOpen = false;
	}

	function handleClickOutside(e: MouseEvent) {
		if (headerEl && !headerEl.contains(e.target as Node)) {
			closeAllDropdowns();
			mobileMenuOpen = false;
		}
	}

	onMount(() => {
		document.addEventListener('click', handleClickOutside);
		return () => document.removeEventListener('click', handleClickOutside);
	});
</script>

<header class="header" bind:this={headerEl}>
	<div class="container header-inner">
		<a href="/" class="logo" aria-label="JametLang Beranda">
			<span class="logo-text hanacaraka">ꦗꦩꦺꦠ꧀ꦭꦁ</span>
			<span class="logo-subtitle">JametLang</span>
		</a>

		<nav class="nav-desktop" aria-label="Navigasi Utama">
			<ul>
				{#each navItems as item}
					<li>
						{#if item.dropdown}
							<button
								class="nav-dropdown"
								aria-expanded={item.name === 'Dokumentasi' ? docsOpen : tutorialsOpen}
								onclick={() => {
									if (item.name === 'Dokumentasi') {
										docsOpen = !docsOpen;
										tutorialsOpen = false;
									}
									if (item.name === 'Tutorial') {
										tutorialsOpen = !tutorialsOpen;
										docsOpen = false;
									}
								}}
							>
								{item.name}
								<ChevronDown size={16} />
							</button>
							<div class="dropdown-menu" class:open={item.name === 'Dokumentasi' ? docsOpen : tutorialsOpen}>
								{#if item.name === 'Dokumentasi'}
									<a href="/dokumentasi" onclick={closeAllDropdowns}>Pengenalan</a>
									<a href="/dokumentasi/jenis-data" onclick={closeAllDropdowns}>Jinis Data</a>
									<a href="/dokumentasi/sintaks" onclick={closeAllDropdowns}>Sintaks</a>
									<a href="/dokumentasi/conto" onclick={closeAllDropdowns}>Conto</a>
								{:else}
									<a href="/tutorial" onclick={closeAllDropdowns}>Mulai Belajar</a>
									<a href="/tutorial/dasar" onclick={closeAllDropdowns}>Tutorial Dasar</a>
								{/if}
							</div>
						{:else}
							<a
								href={item.href}
								class:active={$page.url.pathname === item.href}
							>
								{item.name}
							</a>
						{/if}
					</li>
				{/each}
			</ul>
		</nav>

		<button
			class="mobile-toggle"
			aria-label="Buka menu"
			aria-expanded={mobileMenuOpen}
			onclick={toggleMobileMenu}
		>
			{#if mobileMenuOpen}
				<X />
			{:else}
				<Menu />
			{/if}
		</button>
	</div>

	<!-- Mobile Menu -->
	<div
		class="mobile-menu"
		class:open={mobileMenuOpen}
	>
		<nav aria-label="Navigasi Mobile">
			<ul>
				{#each navItems as item}
					<li>
						<a href={item.href} onclick={closeMobileMenu}>
							{item.name}
						</a>
						{#if item.dropdown && item.name === 'Dokumentasi'}
							<ul class="mobile-submenu">
								<li><a href="/dokumentasi" onclick={closeMobileMenu}>Pengenalan</a></li>
								<li><a href="/dokumentasi/jenis-data" onclick={closeMobileMenu}>Jinis Data</a></li>
								<li><a href="/dokumentasi/sintaks" onclick={closeMobileMenu}>Sintaks</a></li>
								<li><a href="/dokumentasi/conto" onclick={closeMobileMenu}>Conto</a></li>
							</ul>
						{/if}
						{#if item.dropdown && item.name === 'Tutorial'}
							<ul class="mobile-submenu">
								<li><a href="/tutorial" onclick={closeMobileMenu}>Mulai Belajar</a></li>
								<li><a href="/tutorial/dasar" onclick={closeMobileMenu}>Tutorial Dasar</a></li>
								<li><a href="/tutorial/lanjut" onclick={closeMobileMenu}>Tutorial Lanjut</a></li>
							</ul>
						{/if}
					</li>
				{/each}
			</ul>
		</nav>
	</div>
</header>

<style>
	.header {
		position: sticky;
		top: 0;
		z-index: 100;
		background: linear-gradient(135deg, #5D4037 0%, #8D6E63 100%);
		box-shadow: 0 2px 10px rgba(0, 0, 0, 0.2);
		border-bottom: 3px solid #D4AF37;
	}

	.header-inner {
		display: flex;
		align-items: center;
		justify-content: space-between;
		padding: 0.75rem 1rem;
	}

	.logo {
		display: flex;
		flex-direction: column;
		text-decoration: none;
		transition: transform 0.2s;
		min-height: 44px;
		justify-content: center;
	}

	.logo:hover {
		transform: scale(1.02);
	}

	.logo-text {
		font-size: 1.25rem;
		color: #D4AF37;
		line-height: 1.2;
		text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.3);
	}

	.logo-subtitle {
		font-size: 0.75rem;
		color: #F5E6C8;
		font-weight: 500;
		margin-top: 1px;
		letter-spacing: 0.05em;
	}

	/* Desktop Navigation */
	.nav-desktop {
		display: none;
	}

	.nav-desktop ul {
		display: flex;
		list-style: none;
		gap: 0.25rem;
		align-items: center;
		height: 100%;
	}

	.nav-desktop li {
		display: flex;
		align-items: center;
	}

	.nav-desktop a,
	.nav-desktop button {
		color: #F5E6C8;
		text-decoration: none;
		padding: 0.5rem 0.75rem;
		border-radius: 4px;
		transition: all 0.2s;
		font-weight: 500;
		cursor: pointer;
		background: transparent;
		border: none;
		display: flex;
		align-items: center;
		gap: 0.25rem;
		white-space: nowrap;
	}

	.nav-desktop a:hover,
	.nav-desktop a.active,
	.nav-desktop button:hover {
		background: rgba(212, 175, 55, 0.2);
		color: #D4AF37;
	}

	.nav-desktop button.active {
		background: rgba(212, 175, 55, 0.2);
		color: #D4AF37;
	}

	.nav-dropdown {
		position: relative;
		display: flex;
		align-items: center;
	}

	.dropdown-menu {
		position: absolute;
		top: calc(100% + 8px);
		left: 50%;
		transform: translateX(-50%) translateY(-10px);
		background: #1A1A1A;
		min-width: 180px;
		border-radius: 8px;
		box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
		border: 1px solid #D4AF37;
		opacity: 0;
		visibility: hidden;
		transition: all 0.2s;
		padding: 0.5rem 0;
		z-index: 200;
	}

	.dropdown-menu.open {
		opacity: 1;
		visibility: visible;
		transform: translateX(-50%) translateY(0);
	}

	.dropdown-menu a {
		display: block;
		padding: 0.5rem 1rem;
		color: #F5E6C8;
		text-decoration: none;
		border-radius: 0;
	}

	.dropdown-menu a:hover {
		background: rgba(212, 175, 55, 0.1);
	}

	/* Mobile Toggle */
	.mobile-toggle {
		display: flex;
		align-items: center;
		justify-content: center;
		background: transparent;
		border: none;
		color: #F5E6C8;
		cursor: pointer;
		padding: 0.5rem;
		border-radius: 4px;
		transition: background 0.2s;
	}

	.mobile-toggle:hover {
		background: rgba(212, 175, 55, 0.2);
	}

	/* Mobile Menu */
	.mobile-menu {
		position: absolute;
		top: 100%;
		left: 0;
		right: 0;
		background: #1A1A1A;
		max-height: 0;
		overflow: hidden;
		transition: max-height 0.3s ease;
		box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
	}

	.mobile-menu.open {
		max-height: 500px;
	}

	.mobile-menu nav ul {
		list-style: none;
		padding: 0;
		margin: 0;
	}

	.mobile-menu nav > ul > li {
		border-bottom: 1px solid rgba(212, 175, 55, 0.2);
	}

	.mobile-menu a {
		display: block;
		padding: 1rem;
		color: #F5E6C8;
		text-decoration: none;
	}

	.mobile-menu a:hover {
		background: rgba(212, 175, 55, 0.1);
	}

	.mobile-submenu {
		background: rgba(0, 0, 0, 0.3);
	}

	.mobile-submenu li {
		border-top: 1px solid rgba(212, 175, 55, 0.1);
	}

	.mobile-submenu a {
		padding-left: 2rem;
		font-size: 0.875rem;
	}

	/* Desktop Responsive */
	@media (min-width: 768px) {
		.nav-desktop {
			display: block;
		}

		.mobile-toggle {
			display: none;
		}
	}
</style>
