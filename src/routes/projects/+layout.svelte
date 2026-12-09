<script lang="ts">
	import '../layout.css';
	import { resolve } from '$app/paths';
	import Toggler from '#lib/components/Toggler.svelte';
	import { fly } from 'svelte/transition';
	import { PanelLeftClose, PanelLeftOpen } from '@lucide/svelte';

	let { children } = $props();

	let isLeftMenuVisible = $state(false);

	$effect(() => {
		isLeftMenuVisible = true;
	});

	let handleLeftMenuVisibility = () => {
		isLeftMenuVisible = !isLeftMenuVisible;
	};

	const navItems = [
		{ label: 'All Projects', href: '/projects' },
		{ label: 'Neon Loom', href: '/projects/neonloom' },
		{ label: 'Kaleora', href: '/projects/kaleora' },
		{ label: 'Stackstore', href: '/projects/stackstore' },
		{ label: 'Obrand', href: '/projects/obrand' },
		{ label: 'Eyecandy', href: '/projects/eyecandy' },
		{ label: 'Metaful', href: '/projects/metaful' }
	];
</script>

<div class="flex h-screen w-full flex-col items-center justify-center overflow-hidden bg-app">
	<header
		class="flex h-15 w-full shrink-0 flex-row items-center justify-between border-b border-slate-300 px-5 text-sm dark:border-zinc-800"
	>
		<div class="flex flex-row items-center gap-4">
			<div
				class="cursor-pointer text-slate-950 dark:text-zinc-200"
				onclick={handleLeftMenuVisibility}
			>
				{#if isLeftMenuVisible}
					<PanelLeftClose />
				{:else}
					<PanelLeftOpen />
				{/if}
			</div>
			<div>
				<a class="  text-slate-950 dark:text-orange-500" href="./"> Home </a>
			</div>
		</div>
		<div class="flex flex-row items-center gap-4">
			<a
				target="_blank"
				class="  text-neutral-700 dark:text-orange-500"
				href="https://apranthilaka.com/"
			>
				@apranthilaka
			</a>
			<a target="_blank" class=" cursor-not-allowed text-neutral-700 dark:text-orange-500" href="#">
				About Me
			</a>
			<Toggler />
		</div>
	</header>

	<main
		class="flex-rowitems-center no-scrollbar flex min-h-0 w-full flex-1 overflow-x-hidden overflow-y-auto bg-app"
	>
		{#if isLeftMenuVisible}
			<div
				in:fly={{ x: -50, duration: 500 }}
				class=" flex w-65 flex-col gap-3 border-r border-slate-300 p-5 text-base dark:border-zinc-800"
			>
				{#each navItems as item (item.label)}
					<a href={resolve(item.href)}>
						{item.label}
					</a>
				{/each}
			</div>
		{/if}
		<div class="w-full overflow-x-auto">
			{@render children()}
		</div>
	</main>
</div>
