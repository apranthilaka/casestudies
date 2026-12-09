<script lang="ts">
	import '../layout.css';
	import favicon from '#lib/assets/favicon.svg';
	import type { LayoutProps } from './$types';
	import Toggler from '#lib/components/Toggler.svelte';
	import { onMount } from 'svelte';
	import { fly } from 'svelte/transition';
	import { PanelLeftClose, PanelLeftOpen } from '@lucide/svelte';
	import { page } from '$app/state';

	let { children }: LayoutProps = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<div class="flex h-screen w-full flex-col items-center justify-center overflow-hidden bg-app">
	<header
		class="flex h-15 w-full shrink-0 flex-row items-center justify-between border-b border-slate-300 px-5 text-sm dark:border-zinc-800"
	>
		<div class="flex flex-row items-center gap-4">
			<div>
				<a class="  text-slate-950 dark:text-orange-500" href="./"> Design Case Studies </a>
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
		<div class="w-full overflow-x-auto">
			{@render children()}
		</div>
		<!-- in:fly={{ y: 20, duration: 500, delay: 1000 }} -->
	</main>
</div>
