<script>
	import Title from '#lib/components/Title.svelte';
	import { fly } from 'svelte/transition';
	import ComponentOne from './components/ComponentOne.svelte';
	let title = 'Beautiful Components';
	let content =
		'I love designing and experimenting with app components. After years of bringing ideas to life in Figma, I moved to code to explore polished interactions, responsive layouts, and real-world behavior—then test the results here.';

	let isVisible = $state(false);

	$effect(() => {
		isVisible = true;
	});
</script>

{#if isVisible}
	<div
		in:fly={{ y: 20, duration: 700 }}
		class="flex h-auto w-full flex-col gap-20 text-slate-800 dark:text-zinc-300"
	>
		<Title {title} {content} />
		<div class="grid auto-rows-200 grid-cols-[repeat(auto-fit,minmax(700px,1fr))] gap-5">
			<div class="flex h-full w-full items-center justify-center rounded-xl border border-line">
				Work In Progress
			</div>
			<div class="flex h-full w-full items-center justify-center rounded-xl border border-line">
				Work In Progress
			</div>
			<div class="flex h-full w-full items-center justify-center rounded-xl border border-line">
				Work In Progress
			</div>
			<div class="flex h-full w-full items-center justify-center rounded-xl border border-line">
				Work In Progress
			</div>
			<div class="flex h-full w-full items-center justify-center rounded-xl border border-line">
				Work In Progress
			</div>
			<div class="flex h-full w-full items-center justify-center rounded-xl border border-line">
				Work In Progress
			</div>
			<div class="flex h-full w-full items-center justify-center rounded-xl border border-line">
				Work In Progress
			</div>
			<div class="flex h-full w-full items-center justify-center rounded-xl border border-line">
				Work In Progress
			</div>
			<div class="flex h-full w-full items-center justify-center rounded-xl border border-line">
				Work In Progress
			</div>
			<div class="flex h-full w-full items-center justify-center rounded-xl border border-line">
				Work In Progress
			</div>
			<div class="flex h-full w-full items-center justify-center rounded-xl border border-line">
				Work In Progress
			</div>
			<div class="flex h-full w-full items-center justify-center rounded-xl border border-line">
				Work In Progress
			</div>
			<div class="flex h-full w-full items-center justify-center rounded-xl border border-line">
				Work In Progress
			</div>
			<div class="flex h-full w-full items-center justify-center rounded-xl border border-line">
				Work In Progress
			</div>
			<div class="flex h-full w-full items-center justify-center rounded-xl border border-line">
				Work In Progress
			</div>
		</div>
	</div>
{/if}
