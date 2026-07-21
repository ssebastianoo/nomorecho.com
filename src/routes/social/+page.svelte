<script lang="ts">
	import Folder from "$lib/components/Folder.svelte";

	let containerEl = $state<HTMLDivElement>();
	let isSelecting = $state(false);
	let selectionStartX = $state(0);
	let selectionStartY = $state(0);
	let selectionX = $state(0);
	let selectionY = $state(0);
	let selectionWidth = $state(0);
	let selectionHeight = $state(0);

	const folders = [
		{
			id: "instagram",
			text: "instagram",
			url: "/social/instagram",
			offsetX: -80,
			offsetY: -100
		},
		{
			id: "tiktok",
			text: "tiktok",
			url: "/social/tiktok",
			offsetX: -50,
			offsetY: 100
		}
	] as const;

	function clamp(value: number, min: number, max: number) {
		return Math.min(Math.max(value, min), max);
	}

	function getRelativePoint(clientX: number, clientY: number) {
		if (!containerEl) return { x: 0, y: 0 };

		const rect = containerEl.getBoundingClientRect();
		return {
			x: clamp(clientX - rect.left, 0, rect.width),
			y: clamp(clientY - rect.top, 0, rect.height)
		};
	}

	function handleContainerPointerDown(event: PointerEvent) {
		if (!containerEl || event.button !== 0) return;
		if (event.target instanceof Element && event.target.closest("[data-no-selection]")) return;

		const point = getRelativePoint(event.clientX, event.clientY);
		isSelecting = true;
		selectionStartX = point.x;
		selectionStartY = point.y;
		selectionX = point.x;
		selectionY = point.y;
		selectionWidth = 0;
		selectionHeight = 0;
		containerEl.setPointerCapture(event.pointerId);
	}

	function handleContainerPointerMove(event: PointerEvent) {
		if (!isSelecting) return;

		const point = getRelativePoint(event.clientX, event.clientY);
		selectionX = Math.min(selectionStartX, point.x);
		selectionY = Math.min(selectionStartY, point.y);
		selectionWidth = Math.abs(point.x - selectionStartX);
		selectionHeight = Math.abs(point.y - selectionStartY);
	}

	function handleContainerPointerUp(event: PointerEvent) {
		if (!containerEl) return;
		isSelecting = false;
		if (containerEl.hasPointerCapture(event.pointerId)) {
			containerEl.releasePointerCapture(event.pointerId);
		}
	}
</script>

<div
	bind:this={containerEl}
	class="relative min-h-svh select-none p-2 flex flex-col justify-between"
	role="application"
	aria-label="Desktop area"
	onpointerdown={handleContainerPointerDown}
	onpointermove={handleContainerPointerMove}
	onpointerup={handleContainerPointerUp}
	onpointercancel={handleContainerPointerUp}
>
	<div>
		<a href="/" class="inline-block hover:opacity-80 transition-opacity" data-no-selection>
			<div class="-space-y-9">
				<h1 class="text-6xl tracking-wide leading-15">nomorecho</h1>
				<p class="text-6xl opacity-50 tracking-wide leading-15">nomorecho</p>
				<p class="text-6xl opacity-30 tracking-wide leading-15">nomorecho</p>
				<p class="text-6xl opacity-10 tracking-wide leading-15">nomorecho</p>
			</div>
		</a>
		<div class="mt-2">
			<a
				href="/"
				class="text-2xl opacity-70 hover:opacity-100 hover:underline tracking-wide flex items-center gap-1"
				data-no-selection
			>
				<svg
					xmlns="http://www.w3.org/2000/svg"
					width="24"
					height="24"
					viewBox="0 0 24 24"
					fill="none"
					stroke="currentColor"
					stroke-width="2"
					stroke-linecap="round"
					stroke-linejoin="round"
					class="lucide lucide-arrow-left-icon lucide-arrow-left"
					><path d="m12 19-7-7 7-7" /><path d="M19 12H5" /></svg
				>
				home
			</a>
		</div>
	</div>

	{#each folders as folder (folder.id)}
		<Folder
			bind:containerEl
			text={folder.text}
			centerOffsetX={folder.offsetX}
			centerOffsetY={folder.offsetY}
			onclick={() => (location.href = folder.url)}
		/>
	{/each}

	{#if isSelecting && selectionWidth > 0 && selectionHeight > 0}
		<div class="pointer-events-none absolute inset-0 z-30">
			<div
				class="absolute rounded-xs border border-blue-400/90 bg-blue-400/20 shadow-[inset_0_0_0_1px_rgba(255,255,255,0.35)]"
				style={`left:${selectionX}px;top:${selectionY}px;width:${selectionWidth}px;height:${selectionHeight}px;`}
			></div>
		</div>
	{/if}

	<div class="text-pink-arc text-4xl text-right">
		<p class="leading-13">pink arc [#ce79b1]<br />out now</p>
	</div>

	<footer class="overflow-hidden whitespace-nowrap">
		<div class="footer-marquee text-4xl">
			<span>WE WANTED TO USE SQUARE BRACKETS BUT DISTROKID DIDN'T LET US</span>
			<span aria-hidden="true">WE WANTED TO USE SQUARE BRACKETS BUT DISTROKID DIDN'T LET US</span>
			<span aria-hidden="true">WE WANTED TO USE SQUARE BRACKETS BUT DISTROKID DIDN'T LET US</span>
			<span aria-hidden="true">WE WANTED TO USE SQUARE BRACKETS BUT DISTROKID DIDN'T LET US</span>
			<span aria-hidden="true">WE WANTED TO USE SQUARE BRACKETS BUT DISTROKID DIDN'T LET US</span>
			<span aria-hidden="true">WE WANTED TO USE SQUARE BRACKETS BUT DISTROKID DIDN'T LET US</span>
		</div>
	</footer>
</div>

<style>
	.footer-marquee {
		display: inline-flex;
		gap: 2rem;
		min-width: max-content;
		animation: marquee 40s linear infinite;
	}

	@keyframes marquee {
		from {
			transform: translateX(0);
		}
		to {
			transform: translateX(calc(-50% - 1rem));
		}
	}
</style>
