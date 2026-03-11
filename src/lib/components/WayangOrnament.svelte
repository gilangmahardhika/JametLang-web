<script lang="ts">
	interface Props {
		size?: number;
		position?: 'top' | 'bottom' | 'left' | 'right' | 'center';
		className?: string;
	}

	let { size = 60, position = 'top', className = '' }: Props = $props();
</script>

<div
	class="wayang-ornament {className} wayang-{position}"
	style="--ornament-size: {size}px"
	role="presentation"
	aria-hidden="true"
>
	<img src="/wayang/ornament.svg" alt="" width={size} height={size} />
</div>

<style>
	.wayang-ornament {
		display: inline-block;
		opacity: 0.3;
	}

	.wayang-top {
		position: absolute;
		top: 1rem;
		left: 50%;
		transform: translateX(-50%);
	}

	.wayang-bottom {
		position: absolute;
		bottom: 1rem;
		left: 50%;
		transform: translateX(-50%);
	}

	.wayang-left {
		position: absolute;
		left: 1rem;
		top: 50%;
		transform: translateY(-50%);
	}

	.wayang-right {
		position: absolute;
		right: 1rem;
		top: 50%;
		transform: translateY(-50%);
	}

	.wayang-center {
		position: absolute;
		left: 50%;
		top: 50%;
		transform: translate(-50%, -50%);
	}

	img {
		display: block;
	}
</style>
