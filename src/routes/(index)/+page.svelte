<script>
	import { fly } from 'svelte/transition';

	let show = $state(false);

	$effect(() => {
		show = true;
	});

	import northbeamPayCover from '#lib/assets/northbeampay/northbeampay1.png';
	import canopymetricsCover from '#lib/assets/canopymetrics/canopymetrics1.png';
	import vanguardFinancialCover from '#lib/assets/vanguardfinancial/vanguardvinancial1.png';
	import StackStoreCover from '#lib/assets/stackstore/stackstore1.png';
	import eyeCandyCover from '#lib/assets/eyeCandy/eyecandy1.jpg';

	let projectList = $state([
		{
			projectName: '01. Northbeam Pay',
			projectCover: northbeamPayCover,
			description:
				'Clearpath for Northbeam Pay, Redesigning a small-business payments platform to replace fragmented screens with clear transaction feedback, reliable document uploads, and trustworthy revenue data.',
			projectUrl: '/projects/northbeampay'
		},

		{
			projectName: '02. Canopy Metrics',
			projectCover: canopymetricsCover,
			description:
				'Canopy Metrics Designing an enterprise ESG reporting platform from the ground up to replace scattered supplier spreadsheets with automated emissions tracking and audit-ready compliance.',
			projectUrl: '/projects/canopymetrics'
		},
		{
			projectName: '03. Vanguard Financial',
			projectCover: vanguardFinancialCover,
			description:
				'Vanguard Financial Systems (VFS) for Aether Treasury Redesigning an enterprise treasury platform to replace manual spreadsheets with real-time cash tracking and automated currency hedging.',
			projectUrl: '/projects/vanguardfinancial'
		},
		{
			projectName: '04. StackStore',
			projectCover: StackStoreCover,
			description:
				'StackStore UX Revamp As part of a recent UX initiative, I collaborated with a local e-commerce platform to audit the existing experience and solve critical usability bottlenecks. This case study highlights key friction points discovered during the audit and details the targeted design solutions implemented to optimize the overall user journey.',
			projectUrl: '/projects/stackstore'
		},
		{
			projectName: '05. Components',
			projectCover: eyeCandyCover,
			description:
				'I love designing and experimenting with app components. After years of bringing ideas to life in Figma, I moved to code to explore polished interactions, responsive layouts, and real-world behavior—then test the results here.',
			projectUrl: '/projects/eyecandy'
		},
		{
			projectName: '06. Northbeam Pay',
			projectCover: northbeamPayCover,
			description:
				'Clearpath for Northbeam Pay, Redesigning a small-business payments platform to replace fragmented screens with clear transaction feedback, reliable document uploads, and trustworthy revenue data.',
			projectUrl: '/projects/northbeampay'
		},

		{
			projectName: '07. Canopy Metrics',
			projectCover: canopymetricsCover,
			description:
				'Canopy Metrics Designing an enterprise ESG reporting platform from the ground up to replace scattered supplier spreadsheets with automated emissions tracking and audit-ready compliance.',
			projectUrl: '/projects/canopymetrics'
		},
		{
			projectName: '08. Vanguard Financial',
			projectCover: vanguardFinancialCover,
			description:
				'Vanguard Financial Systems (VFS) for Aether Treasury Redesigning an enterprise treasury platform to replace manual spreadsheets with real-time cash tracking and automated currency hedging.',
			projectUrl: '/projects/vanguardfinancial'
		}
	]);
</script>

<div class="flex flex-col items-center gap-10 p-10">
	<div class="grid w-full grid-cols-[repeat(auto-fit,minmax(min(100%,500px),1fr))] gap-10">
		{#each projectList as project, index (project.projectName)}
			<a
				href={project.projectUrl}
				in:fly|global={{ y: 50, duration: 500, delay: 100 + index * 150 }}
				class="flex flex-col overflow-hidden rounded-xl shadow-sm transition-all duration-300 ease-out hover:scale-[1.03]"
			>
				<div class="aspect-4/3 overflow-clip">
					<img class="h-full w-full object-cover" src={project.projectCover} alt="" />
				</div>
				<div class="flex-1 bg-white px-7 py-5">
					<p class="text-lg font-semibold">
						{project.projectName}
					</p>
					<p class=" line-clamp-2 text-slate-500">
						{project.description}
					</p>
				</div>
			</a>
		{/each}
	</div>

	<div
		class="flex h-full min-h-[500px] w-full max-w-[1800px] items-center justify-center rounded-xl bg-neutral-100 dark:bg-neutral-900 dark:text-neutral-500"
	>
		{#if show}
			<div in:fly={{ y: 20, duration: 700 }} class="flex flex-col items-center justify-center p-10">
				<div class="mb-2 text-lg font-semibold text-slate-950 dark:text-zinc-300">
					Migrating Components, Projects are Launching Soon!.
				</div>
				<span class="my-1 dark:text-orange-500">⌁</span>

				<div class="mb-2 text-center">
					<span class=" text-slate-500 dark:text-neutral-500">Current Stack</span>

					<div class="  text-slate-700 dark:text-orange-500">
						Sveltekit • Tailwind4 • Cloudflare
					</div>
					<div class="  text-slate-400 dark:text-neutral-300">
						Prevoius: React/NextJS • Shadcn • StoryBook • Vanila JS & CSS
					</div>
				</div>

				<span class="my-1 dark:text-orange-500">⌁</span>

				<div class="mb-2 text-center">
					<span class=" text-slate-500 dark:text-neutral-500">Status</span>

					<div class=" text-sm text-slate-700 dark:text-orange-500">
						Migrating Projects & Components
					</div>
				</div>
				<div
					class="mt-10 rounded-md border border-neutral-300 px-5 py-2 dark:border-neutral-500 dark:text-neutral-200"
				>
					<a href="/projects"> All Projects</a>
				</div>
			</div>
		{/if}
	</div>
</div>
