<script>
	import Title from '#lib/components/Title.svelte';
	import Heading from '#lib/components/Heading.svelte';
	import { fly } from 'svelte/transition';

	import northbeampay1 from '#lib/assets/northbeampay/northbeampay1.png';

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
			heading="Clearpath for Northbeam Pay"
			content="Redesigning a small-business payments platform to replace fragmented screens with clear transaction feedback, reliable document uploads, and trustworthy revenue data."
		/>

		<Title
			title="The Context"
			content="Northbeam Pay is a mid-sized payments platform built for small businesses. Over 14 weeks, I led the product design of Clearpath, a comprehensive overhaul of its dashboard, document upload, checkout confirmation, and onboarding flows to unify five separately built product areas into a single cohesive experience."
		/>

		<div
			class=" transition- flex aspect-4/3 w-full flex-col gap-3 overflow-hidden rounded-2xl bg-white transition-all duration-300 hover:scale-[1.09] dark:border-zinc-700 dark:bg-zinc-800"
			in:fly={{ y: 20, duration: 700, delay: 300 }}
		>
			<div>
				<img src={northbeampay1} alt="Neon Loom project preview" />
			</div>
			<div class="h-5 text-sm italic">
				Exploration 01 — Testing card surfaces, typographic contrast, and functional status accents
			</div>
		</div>

		<Title
			title="The Problems"
			content="While Northbeam’s customers could move money, they couldn't easily tell what had happened to it because different squads had built each screen in isolation. Support data, funnel metrics, and eight user interviews revealed three major friction points: generic confirmation screens forced users to refresh pages or screenshot receipts just to verify payments, silent document upload failures caused applicants to abandon onboarding, and conflicting date logic across three separate revenue screens made business owners distrust their financial totals."
		/>

		<Title
			title="The Strategy"
			content="Guided by four core principles—saying what happened in plain words, always showing progress, giving every card a single job, and prioritizing calm over cleverness—I structured the redesign around immediate proof and built-in error recovery. Rather than treating the project as five disconnected screens, I planned a unified user journey from sign-in to a downloadable receipt where failed uploads or payments explain what went wrong and offer a clear path forward instead of a dead end."
		/>

		<Title
			title="What I Redesigned"
			content="I built Clearpath as a modular design system of reusable Figma and React components rather than static, one-off pages. Using a clean visual language with semantic color roles—green for success, blue for progress, and grey for supporting details—I unified the dashboard metrics, added real-time progress states to document uploads, and created actionable, permanent receipt cards so users no longer had to dig through emails or contact support to confirm an order."
		/>

		<Title
			title="The Results"
			content="Within eight weeks of launch, the redesign met or exceeded every target established at the start of the project. Payment-related support tickets dropped by 38%, onboarding completion jumped from 54% to 79%, first-attempt document upload success rose from 71% to 93%, and dashboard comprehension improved from 58% to 84%—even eliminating the need for support agents to use a separate lookup tool to check order statuses."
		/>

		<Title
			title="First Design Ideas"
			content="To align on aesthetic direction early, I created an initial set of exploratory UI concepts as a visual sandbox. Rather than representing finished features, these screens use placeholder layouts and copy to test visual rhythm, card hierarchy, and overall product personality. Everything shown here is early-stage exploratory work."
		/>

		<Title
			title="What’s About to Come"
			content="There is much more on the way as this visual direction takes shape. Once the look and feel are approved and NeonLoom's brand guidelines are established, the project will expand into real, functional components, full marketing and product websites, interactive dashboards, and eventually a complete design system to support the platform as it scales."
		/>
	</main>
{/if}
