<script lang="ts">
	export let type: 'kawung' | 'parang' | 'sekar-jagad' = 'kawung';
	export let opacity: number = 0.05;
	export let position: 'background' | 'border' = 'background';
	export let className: string = '';
</script>

{#if position === 'background'}
	<div
		class="batik-background {className}"
		style:background-image="url('/batik/{type}.svg')"
		style:opacity={opacity}
	></div>
{:else}
	<div class="batik-border {className}" role="presentation" aria-hidden="true"></div>
{/if}

<style>
	.batik-background {
		position: absolute;
		inset: 0;
		background-repeat: repeat;
		background-size: 100px 100px;
		pointer-events: none;
		z-index: 0;
	}

	.batik-border {
		position: relative;
	}

	.batik-border::before {
		content: '';
		position: absolute;
		top: 0;
		left: 0;
		right: 0;
		height: 8px;
		background: repeating-linear-gradient(
			45deg,
			#B8860B,
			#B8860B 2px,
			#FFC107 2px,
			#FFC107 4px
		);
	}
</style>
