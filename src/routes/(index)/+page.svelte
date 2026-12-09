<script>
	import { fly } from 'svelte/transition';

	let show = $state(false);

	$effect(() => {
		show = true;
	});

	import projectOneCover from '#lib/assets/neonloom/neon-loom-1.png';
	import projectTwoCover from '#lib/assets/neonloom/neon-loom-2.png';
	import projectThreeCover from '#lib/assets/neonloom/neon-loom-1.png';
	import projectFourCover from '#lib/assets/neonloom/neon-loom-2.png';
	import projectFiveCover from '#lib/assets/neonloom/neon-loom-1.png';
	import projectSixCover from '#lib/assets/neonloom/neon-loom-2.png';

	let projectList = $state([
		{
			projectName: 'Project one',
			projectCover: projectOneCover,
			description:
				'Lorem ipsum dolor sit amet consectetur adipisicing elit. Corrupti consequuntur non autem qui quaerat, sed alias.'
		},
		{
			projectName: 'Project two',
			projectCover: projectTwoCover,
			description:
				'Lorem ipsum dolor sit amet consectetur adipisicing elit. Corrupti consequuntur non autem qui quaerat, sed alias.'
		},
		{
			projectName: 'Project three',
			projectCover: projectThreeCover,
			description:
				'Lorem ipsum dolor sit amet consectetur adipisicing elit. Corrupti consequuntur non autem qui quaerat, sed alias.'
		},
		{
			projectName: 'Project four',
			projectCover: projectFourCover,
			description:
				'Lorem ipsum dolor sit amet consectetur adipisicing elit. Corrupti consequuntur non autem qui quaerat, sed alias.'
		},
		{
			projectName: 'Project five',
			projectCover: projectFiveCover,
			description:
				'Lorem ipsum dolor sit amet consectetur adipisicing elit. Corrupti consequuntur non autem qui quaerat, sed alias.'
		},
		{
			projectName: 'Project siz',
			projectCover: projectSixCover,
			description:
				'Lorem ipsum dolor sit amet consectetur adipisicing elit. Corrupti consequuntur non autem qui quaerat, sed alias.'
		}
	]);
</script>

<div class="flex flex-col items-center gap-10 p-10">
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

	<div class="grid w-full max-w-[1800px] grid-cols-[repeat(auto-fit,minmax(500px,1fr))] gap-10">
		{#each projectList as project, index (project.projectName)}
			<div
				in:fly|global={{ y: 50, duration: 500, delay: 100 + index * 150 }}
				class=" flex flex-col overflow-hidden rounded-xl shadow-sm"
			>
				<div class="aspect-4/3">
					<img src={project.projectCover} alt="" />
				</div>
				<div class="bg-white px-7 py-5">
					<p class="text-lg font-semibold">
						{project.projectName}
					</p>
					<p class=" text-slate-500">
						{project.description}
					</p>
				</div>
			</div>
		{/each}
	</div>
</div>
