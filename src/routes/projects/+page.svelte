<script>
	import { fly } from 'svelte/transition';

	let show = $state(false);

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
