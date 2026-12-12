<script>
	import Title from '#lib/components/Title.svelte';
	import Heading from '#lib/components/Heading.svelte';
	import { fly } from 'svelte/transition';

	import canopymetrics1 from '#lib/assets/canopymetrics/canopymetrics1.png';
	import canopymetrics2 from '#lib/assets/canopymetrics/canopymetrics2.png';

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
			heading="Canopy Metrics"
			content="Canopy Metrics Designing an enterprise ESG reporting platform from the ground up to replace scattered supplier spreadsheets with automated emissions tracking and audit-ready compliance.
"
		/>

		<Title
			title="The Context"
			content="Canopy Metrics is a cloud sustainability and ESG compliance platform built for global mid-market manufacturers managing complex supply chains. Over 16 weeks, I led the end-to-end product design of the platform from zero to one—defining the core architecture, data ingestion flows, carbon calculation workspaces, and executive audit dashboards—to help sustainability teams meet strict international disclosure standards without relying on external consultants."
		/>
		<div
			class=" transition- flex aspect-4/3 w-full flex-col gap-3 overflow-hidden rounded-2xl bg-white transition-all duration-300 hover:scale-[1.09] dark:border-zinc-700 dark:bg-zinc-800"
			in:fly={{ y: 20, duration: 700, delay: 300 }}
		>
			<div>
				<img src={canopymetrics1} alt="Neon Loom project preview" />
			</div>
			<div class="h-5 text-sm italic">
				Exploration 01 — Testing card surfaces, typographic contrast, and functional status accents
			</div>
		</div>
		<Title
			title="The Problems"
			content="Before Canopy Metrics, sustainability managers were forced to compile annual ESG reports using massive, error-prone spreadsheets and disconnected email chains. Shadowing 12 ESG directors and analyzing existing regulatory workflows revealed three major challenges: raw utility and supplier data arrived in incompatible formats with no standardized validation, complex Scope 3 emissions calculations felt like an opaque black box that eroded stakeholder trust, and compliance officers had no central way to track which regional facilities were delaying final audit sign-offs.
"
		/>

		<Title
			title="The Strategy"
			content="Starting from a blank canvas, I architected the platform around a transparent, end-to-end reporting loop (Collect → Validate → Calculate → Audit). My strategy focused on preventing bad data before it entered the system through guided supplier submissions, exposing the exact emission factors and math behind every carbon metric so analysts could trust the outputs, and giving leadership real-time visibility into company-wide audit readiness."
		/>

		<Title
			title="What I Designed"
			content="I built the entire product experience from the ground up using a scalable, modular design system tailored for dense environmental data. First, I designed a guided Data Ingestion Hub that automatically detects missing utility bills and walks suppliers through fixing formatting errors upon upload. Second, I created an interactive Emissions Breakdown Explorer where analysts can click any carbon total to inspect raw activity logs, conversion formulas, and regional benchmarks. Third, I built an Audit Readiness Portal that compiles verified metrics, supporting evidence, and timestamped executive sign-offs into one-click regulatory exports."
		/>

		<div
			class=" transition- flex aspect-4/3 w-full flex-col gap-3 overflow-hidden rounded-2xl bg-white transition-all duration-300 hover:scale-[1.09] dark:border-zinc-700 dark:bg-zinc-800"
			in:fly={{ y: 20, duration: 700, delay: 300 }}
		>
			<div>
				<img src={canopymetrics2} alt="Neon Loom project preview" />
			</div>
			<div class="h-5 text-sm italic">
				Exploration 01 — Testing card surfaces, typographic contrast, and functional status accents
			</div>
		</div>

		<Title
			title="The Results"
			content="Following its initial rollout across 35 enterprise manufacturing accounts over two quarters, the platform dramatically streamlined how teams handled annual sustainability disclosures. Data collection cycles became 61% faster than clients' previous spreadsheet workflows, cutting weeks of manual reconciliation down to a few days, while first-time supplier data validation hit 92%. Additionally, external audit preparation time dropped by 45%, driving a 28% expansion in multi-facility license adoption."
		/>
	</main>
{/if}
