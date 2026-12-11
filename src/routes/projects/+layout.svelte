<script lang="ts">
	import '../layout.css';
	import { resolve } from '$app/paths';
	import Toggler from '#lib/components/Toggler.svelte';
	import { fly } from 'svelte/transition';
	import { PanelLeftClose, PanelLeftOpen } from '@lucide/svelte';

	import { page } from '$app/state';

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
		{ label: 'North Beam Pay', href: '/projects/northbeampay' },
		{ label: 'Canopy Metrics', href: '/projects/canopymetrics' },
		{ label: 'Vanguard Financial', href: '/projects/vanguardfinancial' },
		{ label: 'Stackstore', href: '/projects/stackstore' },
		{ label: 'Eyecandy', href: '/projects/eyecandy' }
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
				<a class="  text-slate-950 dark:text-orange-500" href="/"> Home </a>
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
				out:fly={{ x: -50, duration: 500 }}
				class=" flex w-62 flex-col gap-1 border border-r border-slate-300 px-2 py-3 pr-5 text-base dark:border-zinc-800"
			>
				{#each navItems as item (item.label)}
					{@const isActive = page.url.pathname === item.href}

					<a
						class="rounded-md px-3 py-2 text-sm font-medium transition-colors {isActive
							? 'bg-blue-600 text-white   dark:bg-orange-500'
							: 'text-gray-700 hover:bg-gray-100 dark:text-gray-400'}"
						href={resolve(item.href)}
					>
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
