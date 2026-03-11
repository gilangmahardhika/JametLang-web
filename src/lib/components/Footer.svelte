<script lang="ts">
	import Github from 'lucide-svelte/icons/github';
	import Twitter from 'lucide-svelte/icons/twitter';
	import Heart from 'lucide-svelte/icons/heart';

	const currentYear = new Date().getFullYear();
</script>

<footer class="footer">
	<div class="batik-accent"></div>
	<div class="container footer-content">
		<div class="footer-main">
			<div class="footer-section">
				<h3 class="hanacaraka">ꦗꦩꦺꦠ꧀ꦭꦁ</h3>
				<p>Bahasa pemrograman dengan sintaks Bahasa Jawa</p>
				<p>Menggabungkan tradisi dan teknologi</p>
			</div>

			<div class="footer-section">
				<h4>Navigasi</h4>
				<ul>
					<li><a href="/">Beranda</a></li>
					<li><a href="/dokumentasi">Dokumentasi</a></li>
					<li><a href="/tutorial">Tutorial</a></li>
					<li><a href="/playground">Playground</a></li>
				</ul>
			</div>

			<div class="footer-section">
				<h4>Sumber Daya</h4>
				<ul>
					<li><a href="/download">Download</a></li>
					<li><a href="/dokumentasi/conto">Conto</a></li>
					<li><a href="/dokumentasi/sintaks">Sintaks</a></li>
				</ul>
			</div>

			<div class="footer-section">
				<h4>Komunitas</h4>
				<div class="social-links">
					<a href="https://github.com" target="_blank" rel="noopener noreferrer" aria-label="GitHub">
						<Github size={20} />
					</a>
					<a href="https://twitter.com" target="_blank" rel="noopener noreferrer" aria-label="Twitter">
						<Twitter size={20} />
					</a>
				</div>
			</div>
		</div>

		<div class="footer-bottom">
			<p>
				Dibuat dengan <Heart size={14} class="heart-icon" /> menggunakan SvelteKit
			</p>
			<p>&copy; {currentYear} JametLang. Semua hak dilindungi.</p>
		</div>
	</div>
</footer>

<style>
	.footer {
		background: linear-gradient(180deg, #2D2D2D 0%, #1A1A1A 100%);
		color: #F5E6C8;
		margin-top: auto;
		position: relative;
	}

	.batik-accent {
		height: 8px;
		background: repeating-linear-gradient(
			45deg,
			#B8860B,
			#B8860B 2px,
			#FFC107 2px,
			#FFC107 4px
		);
	}

	.footer-content {
		padding: 2rem 1rem;
	}

	.footer-main {
		display: grid;
		gap: 2rem;
		margin-bottom: 2rem;
	}

	.footer-section h3 {
		color: #D4AF37;
		font-size: 1.25rem;
		margin-bottom: 0.5rem;
	}

	.footer-section h4 {
		color: #D4AF37;
		font-size: 1rem;
		margin-bottom: 0.75rem;
	}

	.footer-section p {
		font-size: 0.875rem;
		opacity: 0.8;
		margin-bottom: 0.25rem;
	}

	.footer-section ul {
		list-style: none;
		padding: 0;
		margin: 0;
	}

	.footer-section li {
		margin-bottom: 0.5rem;
	}

	.footer-section a {
		color: #F5E6C8;
		text-decoration: none;
		font-size: 0.875rem;
		opacity: 0.8;
		transition: all 0.2s;
	}

	.footer-section a:hover {
		color: #D4AF37;
		opacity: 1;
	}

	.social-links {
		display: flex;
		gap: 1rem;
	}

	.social-links a {
		display: flex;
		align-items: center;
		justify-content: center;
		width: 36px;
		height: 36px;
		background: rgba(212, 175, 55, 0.1);
		border-radius: 50%;
		transition: all 0.2s;
	}

	.social-links a:hover {
		background: #D4AF37;
		color: #1A1A1A;
	}

	.footer-bottom {
		border-top: 1px solid rgba(212, 175, 55, 0.2);
		padding-top: 1.5rem;
		text-align: center;
		font-size: 0.8125rem;
		opacity: 0.7;
	}

	.footer-bottom p {
		margin-bottom: 0.25rem;
	}

	.heart-icon {
		color: #A52A2A;
	}

	@media (min-width: 640px) {
		.footer-main {
			grid-template-columns: repeat(2, 1fr);
		}
	}

	@media (min-width: 900px) {
		.footer-main {
			grid-template-columns: 2fr 1fr 1fr 1fr;
		}
	}
</style>
