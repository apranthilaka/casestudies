<script>
	import Title from '#lib/components/Title.svelte';

	import neonloom1 from '#lib/assets/neonloom/neon-loom-1.png';
	import neonloom2 from '#lib/assets/neonloom/neon-loom-2.png';
	import Heading from '#lib/components/Heading.svelte';
	import Paragraph from '#lib/components/Paragraph.svelte';
	import { fly } from 'svelte/transition';

	let show = $state(false);

	$effect(() => {
		show = true;
	});
</script>

{#if show}
	<main
		in:fly={{ y: 20, duration: 700 }}
		class="flex w-full max-w-[1400px] flex-col items-start justify-start gap-25 p-10"
	>
		<Heading
			heading="NeonLoom — Visual Direction & Look-and-Feel Exploration"
			content="NeonLoom is a modern digital company building intuitive software products aimed at simplifying complex workflows. As NeonLoom prepares for its next phase of growth, the team is establishing a cohesive visual identity to unify its upcoming digital products and web presence."
		/>

		<Title
			title="The Design Challenge"
			content="At this stage, NeonLoom has not yet finalized its formal brand guidelines. The challenge is to define a clear, modern look and feel—establishing how typography, spacing, surface contrast, and functional colors should behave across digital interfaces—before committing to rigid brand rules or full-scale product screens."
		/>

		<div
			class=" flex aspect-4/3 w-full flex-col gap-3 overflow-hidden rounded-2xl bg-white dark:border-zinc-700 dark:bg-zinc-800"
			in:fly={{ y: 20, duration: 700, delay: 300 }}
		>
			<div>
				<img src={neonloom1} alt="Neon Loom project preview" />
			</div>
			<div class="h-5 text-sm italic">
				Exploration 01 — Testing card surfaces, typographic contrast, and functional status accents
			</div>
		</div>

		<Title
			title="First Design Ideas"
			content="To align on aesthetic direction early, I created an initial set of exploratory UI concepts as a visual sandbox. Rather than representing finished features, these screens use placeholder layouts and copy to test visual rhythm, card hierarchy, and overall product personality. Everything shown here is early-stage exploratory work."
		/>

		<div
			class=" aspect-4/3 w-full overflow-hidden rounded-2xl bg-white dark:border-zinc-700 dark:bg-zinc-800"
		>
			<img
				src={neonloom2}
				alt="Neon Loom project preview rounded-lg overflow-hidden border border-black"
			/>
			<div class="text-sm italic">
				Exploration 02 — Evaluating modular grid spacing, data visualization tones, and
				transactional feedback states
			</div>
		</div>

		<Title
			title="What’s About to Come"
			content="There is much more on the way as this visual direction takes shape. Once the look and feel are approved and NeonLoom's brand guidelines are established, the project will expand into real, functional components, full marketing and product websites, interactive dashboards, and eventually a complete design system to support the platform as it scales."
		/>
	</main>
{/if}
