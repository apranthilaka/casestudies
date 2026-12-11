<script>
	import { fly } from 'svelte/transition';

	let show = $state(false);

	import northbeamPayCover from '#lib/assets/northbeampay/northbeampay1.png';
	import canopymetricsCover from '#lib/assets/canopymetrics/canopymetrics1.png';
	import vanguardFinancialCover from '#lib/assets/vanguardfinancial/vanguardvinancial1.png';
	import StackStoreCover from '#lib/assets/stackstore/stackstore1.png';
	import StackStoreCover2 from '#lib/assets/stackstore/stackstore2.jpg';
	import eyeCandyCover from '#lib/assets/eyeCandy/eyecandy1.jpg';

	let projectList = $state([
		{
			projectName: '01. Northbeam Pay',
			projectCover: northbeamPayCover,
			description:
				'Clearpath for Northbeam Pay Redesigning a small-business payments platform to replace fragmented screens with clear transaction feedback, reliable document uploads, and trustworthy revenue data.',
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
				'Clearpath for Northbeam Pay Redesigning a small-business payments platform to replace fragmented screens with clear transaction feedback, reliable document uploads, and trustworthy revenue data.',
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
		},
		{
			projectName: '09. StackStore',
			projectCover: StackStoreCover2,
			description:
				'StackStore UX Revamp As part of a recent UX initiative, I collaborated with a local e-commerce platform to audit the existing experience and solve critical usability bottlenecks. This case study highlights key friction points discovered during the audit and details the targeted design solutions implemented to optimize the overall user journey.',
			projectUrl: '/projects/stackstore'
		}
	]);
</script>

<div class="flex flex-col items-center gap-10 p-10">
	<div
		class="grid w-full max-w-[1800px] grid-cols-[repeat(auto-fit,minmax(min(100%,500px),1fr))] gap-10"
	>
		{#each projectList as project, index (project.projectName)}
			<a
				href={project.projectUrl}
				in:fly|global={{ y: 50, duration: 500, delay: 100 + index * 150 }}
				class="flex flex-col overflow-hidden rounded-xl shadow-sm transition-all duration-300 ease-out hover:scale-[1.03]"
			>
				<div class="aspect-4/3 overflow-hidden">
					<img
						src={project.projectCover}
						alt={project.projectName}
						class="h-full w-full object-cover"
					/>
				</div>
				<div class="flex-1 bg-white px-7 py-5">
					<p class="line-clamp-3 text-lg font-semibold">
						{project.projectName}
					</p>
					<p class="line-clamp-2 text-slate-500">
						{project.description}
					</p>
				</div>
			</a>
		{/each}
	</div>
</div>
