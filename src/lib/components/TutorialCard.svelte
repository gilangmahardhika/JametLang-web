<script lang="ts">
	import ChevronRight from 'lucide-svelte/icons/chevron-right';
	import Clock from 'lucide-svelte/icons/clock';
	import BookOpen from 'lucide-svelte/icons/book-open';

	interface Props {
		title: string;
		description: string;
		duration: string;
		level: 'pemula' | 'menengah' | 'lanjut';
		slug: string;
		completed?: boolean;
		locked?: boolean;
	}

	let { title, description, duration, level, slug, completed = false, locked = false }: Props = $props();

	const levelColors = {
		pemula: '#4CAF50',
		menengah: '#FFC107',
		lanjut: '#8B0000'
	};

	const levelLabels = {
		pemula: 'Pemula',
		menengah: 'Menengah',
		lanjut: 'Lanjut'
	};
</script>

<a href={locked ? '#' : `/tutorial/${slug}`} class="tutorial-card" class:locked class:completed>
	<div class="card-header">
		<span class="level-badge" style:background-color={levelColors[level]}>
			{levelLabels[level]}
		</span>
		{#if completed}
			<span class="completed-badge">Selesai</span>
		{/if}
	</div>

	<h3 class="card-title">{title}</h3>

	<p class="card-description">{description}</p>

	<div class="card-footer">
		<div class="meta">
			<Clock size={14} />
			<span>{duration}</span>
		</div>
		<div class="action">
			<span>{locked ? 'Terkunci' : 'Mulai'}</span>
			{#if !locked}
				<ChevronRight size={16} />
			{/if}
		</div>
	</div>
</a>

<style>
	.tutorial-card {
		display: flex;
		flex-direction: column;
		background: var(--bg-secondary, #FFFFFF);
		border: 1px solid var(--border-color, #A1887F);
		border-radius: var(--radius-lg, 12px);
		padding: 1.25rem;
		text-decoration: none;
		color: inherit;
		transition: all 0.3s ease;
		position: relative;
		overflow: hidden;
	}

	.tutorial-card::before {
		content: '';
		position: absolute;
		top: 0;
		left: 0;
		right: 0;
		height: 4px;
		background: linear-gradient(90deg, #D4AF37, #B8860B);
		transform: scaleX(0);
		transform-origin: left;
		transition: transform 0.3s ease;
	}

	.tutorial-card:hover::before {
		transform: scaleX(1);
	}

	.tutorial-card:hover {
		transform: translateY(-4px);
		box-shadow: 0 8px 24px rgba(212, 175, 55, 0.2);
		border-color: var(--gold, #D4AF37);
	}

	.tutorial-card.locked {
		opacity: 0.6;
		cursor: not-allowed;
	}

	.tutorial-card.locked:hover {
		transform: none;
		box-shadow: none;
		border-color: var(--border-color, #A1887F);
	}

	.tutorial-card.completed {
		border-color: #4CAF50;
	}

	.card-header {
		display: flex;
		justify-content: space-between;
		align-items: center;
		margin-bottom: 1rem;
	}

	.level-badge {
		padding: 0.25rem 0.75rem;
		border-radius: 20px;
		color: white;
		font-size: 0.75rem;
		font-weight: 600;
		text-transform: uppercase;
		letter-spacing: 0.05em;
	}

	.completed-badge {
		padding: 0.25rem 0.75rem;
		border-radius: 20px;
		background: #4CAF50;
		color: white;
		font-size: 0.75rem;
		font-weight: 600;
		display: flex;
		align-items: center;
		gap: 0.25rem;
	}

	.completed-badge::before {
		content: '✓';
	}

	.card-title {
		font-size: 1.125rem;
		font-weight: 600;
		margin: 0 0 0.75rem 0;
		color: var(--brown-wood, #5D4037);
		line-height: 1.4;
	}

	.card-description {
		font-size: 0.875rem;
		color: var(--text-secondary, #8D6E63);
		line-height: 1.6;
		margin: 0 0 auto 0;
		flex: 1;
	}

	.card-footer {
		display: flex;
		justify-content: space-between;
		align-items: center;
		margin-top: 1.25rem;
		padding-top: 1rem;
		border-top: 1px solid rgba(141, 110, 99, 0.2);
	}

	.meta {
		display: flex;
		align-items: center;
		gap: 0.375rem;
		color: var(--text-secondary, #8D6E63);
		font-size: 0.8125rem;
	}

	.action {
		display: flex;
		align-items: center;
		gap: 0.25rem;
		color: var(--gold-dark, #B8860B);
		font-weight: 600;
		font-size: 0.875rem;
	}

	.tutorial-card.locked .action {
		color: var(--text-secondary, #8D6E63);
	}
</style>
