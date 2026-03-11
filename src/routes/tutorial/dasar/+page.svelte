<script lang="ts">
	import ChevronLeft from 'lucide-svelte/icons/chevron-left';
	import ChevronRight from 'lucide-svelte/icons/chevron-right';
	import CodeBlock from '$lib/components/CodeBlock.svelte';

	const lessons = [
		{ id: 'pengenalan', title: 'Pengenalan' },
		{ id: 'variabel', title: 'Variabel' },
		{ id: 'input-output', title: 'Input Output' },
		{ id: 'kondisi', title: 'Kondisi' },
		{ id: 'looping', title: 'Looping' }
	];

	let currentLesson = $state(0);

	function nextLesson() {
		if (currentLesson < lessons.length - 1) currentLesson++;
	}

	function prevLesson() {
		if (currentLesson > 0) currentLesson--;
	}
</script>

<svelte:head>
	<title>Tutorial Dasar - JametLang</title>
</svelte:head>

<div class="lesson-page">
	<div class="container">
		<div class="lesson-header">
			<a href="/tutorial" class="back-link">
				<ChevronLeft size={18} />
				Kembali ke Tutorial
			</a>
			<h1>Tutorial Dasar</h1>
			<div class="progress-bar">
				<div class="progress-fill" style="width: {(currentLesson + 1) * 20}%"></div>
			</div>
			<p class="lesson-info">Pelajaran {currentLesson + 1} dari {lessons.length}: {lessons[currentLesson].title}</p>
		</div>

		<div class="lesson-content">
			{#if currentLesson === 0}
				<section class="lesson">
					<h2>Pengenalan JametLang</h2>
					<p>
						JametLang adalah bahasa pemrograman sing menggunakan sintaks Bahasa Jawa.
						Bahasa ini dibuat kanggo memudahkan wong Indonesia, utamane wong Jawa,
						kanggo belajar pemrograman.
					</p>

					<h3>Sejarah Singkat</h3>
					<p>
						JametLang miwil taun 2024. Jeneng "Jamet" asale seka gabungan "Jawa" lan "Met"
						(saka "method" ing pemrograman).
					</p>

					<h3>Program Pertama</h3>
					<p>Mari kita buat program paling sederhana:</p>
					<CodeBlock
						code={'// Halo Dunia\ntulis("Halo, Dunia!")\ntulis("Sugeng rawuh ing JametLang")'}
						language="javascript"
						title="halo.jmt"
					/>

					<div class="note">
						<strong>Catatan:</strong> Fungsi <code>tulis()</code> digunakan kanggo
						menampilkan output menyang console.
					</div>
				</section>
			{:else if currentLesson === 1}
				<section class="lesson">
					<h2>Variabel lan Jinis Data</h2>
					<p>Variabel ing JametLang ora perlu deklarasi khusus. Cukup tulis jeneng variabel lan nilaine.</p>

					<h3>Mendeklarasikan Variabel</h3>
					<CodeBlock
						code={'// Variabel tanpa deklarasi\njeneng = "Budi"\numur = 25\ntinggi = 170.5\naktif = bener\n\ntulis("Jeneng: " + jeneng)\ntulis("Umur: " + umur)'}
						language="javascript"
						title="variabel.jmt"
					/>

					<h3>Jinis Data</h3>
					<ul>
						<li><strong>Angka:</strong> 25, 3.14, -10</li>
						<li><strong>Teks:</strong> "Halo", 'Dunia'</li>
						<li><strong>Bolen:</strong> bener, salah</li>
						<li><strong>Daptar:</strong> [1, 2, 3, 4, 5]</li>
					</ul>
				</section>
			{:else if currentLesson === 2}
				<section class="lesson">
					<h2>Input lan Output</h2>

					<h3>Output</h3>
					<p>Fungsi <code>tulis()</code> digunakan kanggo menampilkan output:</p>
					<CodeBlock
						code={'// Output sederhana\ntulis("Halo, Dunia!")\n\n// Output dengan variabel\njeneng = "Budi"\ntulis("Halo, " + jeneng)'}
						language="javascript"
						title="output.jmt"
					/>

					<h3>Input</h3>
					<p>Fungsi <code>waca()</code> digunakan kanggo menerima input saka pengguna:</p>
					<CodeBlock
						code={'// Input dari pengguna\ntulis("Jenengmu sapa?")\njeneng = waca()\ntulis("Sugeng rawuh, " + jeneng)'}
						language="javascript"
						title="input.jmt"
					/>
				</section>
			{:else if currentLesson === 3}
				<section class="lesson">
					<h2>Kondisi lan Percabangan</h2>
					<p>Nggunakake <code>yen</code> lan <code>liyane</code> kanggo percabangan:</p>

					<h3>If-Else Sederhana</h3>
					<CodeBlock
						code={'// Conto If-Else\numur = 18\n\nyen umur >= 18 {\n  tulis("Wis diwasa")\n} liyane {\n  tulis("Masih enom")\n}'}
						language="javascript"
						title="kondisi.jmt"
					/>

					<h3>If-Else If</h3>
					<CodeBlock
						code={'// Conto If-Else If\nnilai = 85\n\nyen nilai >= 90 {\n  tulis("Nilai: A")\n} liyane yen nilai >= 80 {\n  tulis("Nilai: B")\n} liyane {\n  tulis("Nilai: C")\n}'}
						language="javascript"
						title="kondisi2.jmt"
					/>
				</section>
			{:else if currentLesson === 4}
				<section class="lesson">
					<h2>Looping lan Perulangan</h2>

					<h3>For Loop</h3>
					<p>Nggunakake <code>kanggo</code> kanggo perulangan sing ditentukan:</p>
					<CodeBlock
						code={'// For Loop sederhana\nkanggo i saka 1 nganti 5 {\n  tulis("Iterasi: " + i)\n}'}
						language="javascript"
						title="for.jmt"
					/>

					<h3>While Loop</h3>
					<p>Nggunakake <code>nganti</code> kanggo perulangan bersyarat:</p>
					<CodeBlock
						code={'// While Loop\ni = 1\nnganti i <= 5 {\n  tulis("Nilai: " + i)\n  i = i + 1\n}'}
						language="javascript"
						title="while.jmt"
					/>

					<h3>ForEach</h3>
					<CodeBlock
						code={'// ForEach untuk daptar\nbuah = ["Apel", "Jeruk", "Mangga"]\nkanggo item ing buah {\n  tulis(item)\n}'}
						language="javascript"
						title="foreach.jmt"
					/>

					<div class="success">
						<strong>Selamat!</strong> Panjenengan wis menyelesaiaken tutorial dasar.
						Sekarang panjenengan siap kanggo belajar lebih lanjut.
					</div>
				</section>
			{/if}
		</div>

		<div class="lesson-nav">
			<button class="nav-btn" onclick={prevLesson} disabled={currentLesson === 0}>
				<ChevronLeft size={18} />
				Sebelumnya
			</button>
			<button class="nav-btn" onclick={nextLesson} disabled={currentLesson === lessons.length - 1}>
				Selanjutnya
				<ChevronRight size={18} />
			</button>
		</div>
	</div>
</div>

<style>
	.lesson-page {
		padding: 2rem 0;
		background: var(--bg-primary, #FFF8E1);
		min-height: calc(100vh - 200px);
	}

	.back-link {
		display: inline-flex;
		align-items: center;
		gap: 0.5rem;
		color: var(--brown-wood, #5D4037);
		text-decoration: none;
		font-weight: 500;
		margin-bottom: 1rem;
	}

	.back-link:hover {
		color: var(--gold, #D4AF37);
	}

	.lesson-header {
		text-align: center;
		margin-bottom: 2rem;
	}

	.lesson-header h1 {
		font-size: 2rem;
		color: var(--brown-wood, #5D4037);
		margin: 0 0 1rem 0;
	}

	.progress-bar {
		max-width: 400px;
		height: 8px;
		background: rgba(141, 110, 99, 0.3);
		border-radius: 4px;
		margin: 0 auto 0.5rem;
		overflow: hidden;
	}

	.progress-fill {
		height: 100%;
		background: linear-gradient(90deg, var(--gold, #D4AF37), var(--gold-dark, #B8860B));
		transition: width 0.3s ease;
	}

	.lesson-info {
		color: var(--text-secondary, #8D6E63);
		font-size: 0.875rem;
		margin: 0;
	}

	.lesson-content {
		background: var(--bg-secondary, #FFFFFF);
		border: 1px solid var(--border-color, #A1887F);
		border-radius: var(--radius-lg, 12px);
		padding: 2rem;
		max-width: 800px;
		margin: 0 auto 2rem;
	}

	.lesson h2 {
		font-size: 1.75rem;
		color: var(--brown-wood, #5D4037);
		margin: 0 0 1rem 0;
	}

	.lesson h3 {
		font-size: 1.25rem;
		color: var(--brown-light, #8D6E63);
		margin: 1.5rem 0 0.75rem 0;
	}

	.lesson p, .lesson li {
		color: var(--text-secondary, #8D6E63);
		line-height: 1.7;
	}

	.lesson ul {
		padding-left: 1.5rem;
		margin-bottom: 1rem;
	}

	.note, .success {
		padding: 1rem 1.25rem;
		border-radius: 8px;
		margin: 1.5rem 0;
	}

	.note {
		background: rgba(255, 193, 7, 0.1);
		border-left: 4px solid var(--gold, #D4AF37);
	}

	.success {
		background: rgba(76, 175, 80, 0.1);
		border-left: 4px solid #4CAF50;
	}

	.note code, .lesson code {
		background: var(--brown-wood, #5D4037);
		color: var(--gold, #D4AF37);
		padding: 0.125rem 0.5rem;
		border-radius: 4px;
		font-family: 'Fira Code', monospace;
		font-size: 0.875rem;
	}

	.lesson-nav {
		display: flex;
		justify-content: space-between;
		max-width: 800px;
		margin: 0 auto;
	}

	.nav-btn {
		display: flex;
		align-items: center;
		gap: 0.5rem;
		padding: 0.75rem 1.5rem;
		background: var(--brown-wood, #5D4037);
		color: #F5E6C8;
		border: none;
		border-radius: 8px;
		font-weight: 500;
		cursor: pointer;
		transition: all 0.2s;
	}

	.nav-btn:hover:not(:disabled) {
		background: var(--gold, #D4AF37);
		color: var(--black, #1A1A1A);
	}

	.nav-btn:disabled {
		opacity: 0.5;
		cursor: not-allowed;
	}
</style>
