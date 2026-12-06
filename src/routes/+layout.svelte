<script lang="ts">
	import './layout.css';
	import favicon from '#lib/assets/favicon.svg';
	import type { LayoutProps } from './$types';
	import Toggler from '#lib/components/Toggler.svelte';
	import { onMount } from 'svelte';
	import { fly } from 'svelte/transition';
	import { PanelLeftClose, PanelLeftOpen } from '@lucide/svelte';
	import { page } from '$app/state';

	let { children }: LayoutProps = $props();

	let isLeftMenuVisible = $state(true);

	onMount(() => {
		const mediaQuery = window.matchMedia('(max-width: 799px)');
		const updateMenuVisibility = () => {
			isLeftMenuVisible = !mediaQuery.matches;
		};

		updateMenuVisibility();
		mediaQuery.addEventListener('change', updateMenuVisibility);

		return () => mediaQuery.removeEventListener('change', updateMenuVisibility);
	});

	let handleLeftMenuVisibility = () => {
		isLeftMenuVisible = !isLeftMenuVisible;
	};

	const navItems = [
		{ label: 'Home', href: '/' },
		{ label: 'Neon Loom', href: '/neonloom' },
		{ label: 'Kaleora', href: '/kaleora' },
		{ label: 'Stackstore', href: '/stackstore' },
		{ label: 'Obrand', href: '/obrand' },
		{ label: 'Eyecandy', href: '/eyecandy' },
		{ label: 'Metaful', href: '/metaful' }
	];

	function isActive(href: string) {
		if (href === '/') return page.url.pathname === '/';

		return page.url.pathname === href || page.url.pathname.startsWith(`${href}/`);
	}
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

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
				<a class=" font-jetbrains text-slate-950 dark:text-orange-500" href="./"> @components </a>
			</div>
		</div>
		<div class="flex flex-row items-center gap-4">
			<a
				target="_blank"
				class=" font-jetbrains text-neutral-700 dark:text-orange-500"
				href="https://apranthilaka.com/"
			>
				@apranthilaka
			</a>
			<a
				target="_blank"
				class=" cursor-not-allowed font-jetbrains text-neutral-700 dark:text-orange-500"
				href="#"
			>
				About Me
			</a>
			<!-- <Toggler /> -->
		</div>
	</header>

	<main
		class="flex-rowitems-center no-scrollbar flex min-h-0 w-full flex-1 overflow-x-hidden overflow-y-auto bg-app"
	>
		{#if isLeftMenuVisible}
			<div
				class=" flex w-65 flex-col gap-3 border-r border-slate-300 p-5 text-base dark:border-zinc-800"
				in:fly={{ x: -20, duration: 500 }}
				out:fly={{ x: -20, duration: 500 }}
			>
				{#each navItems as item (item.label)}
					<a
						href={item.href}
						aria-current={isActive(item.href) ? 'page' : undefined}
						class:font-semibold={isActive(item.href)}
						class:text-slate-950={isActive(item.href)}
						class:dark:text-orange-500={isActive(item.href)}
						class:text-slate-700={!isActive(item.href)}
						class:dark:text-zinc-400={!isActive(item.href)}
					>
						{item.label}
					</a>
				{/each}
			</div>
		{/if}
		<div
			in:fly={{ x: -20, duration: 500, delay: 500 }}
			out:fly={{ x: -20, duration: 500 }}
			class="w-full overflow-x-auto"
		>
			{@render children()}
		</div>
	</main>
</div>
