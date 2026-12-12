<script>
	import Title from '#lib/components/Title.svelte';

	import vanguardFinancial1 from '#lib/assets/vanguardfinancial/vanguardvinancial1.png';
	import Heading from '#lib/components/Heading.svelte';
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
			heading="Vanguard Financial"
			content="Vanguard Financial Systems (VFS) for Aether Treasury Redesigning an enterprise treasury platform to replace manual spreadsheets with real-time cash tracking and automated currency hedging."
		/>

		<Title
			title="1. The Context"
			content="Aether Treasury builds financial software (VFS) for large, multi-national companies to manage their global cash and protect against foreign currency fluctuations. Although the platform had strong backend bank connections, finance teams weren't using it—instead, they exported raw data into Excel every morning to calculate numbers manually and emailed executives for trade approvals."
		/>

		<div
			class=" transition- flex aspect-4/3 w-full flex-col gap-3 overflow-hidden rounded-2xl bg-white transition-all duration-300 hover:scale-[1.09] dark:border-zinc-700 dark:bg-zinc-800"
		>
			<img
				src={vanguardFinancial1}
				alt="Neon Loom project preview rounded-lg overflow-hidden border border-black"
			/>
		</div>

		<Title
			title="2. The Problems
"
			content="After shadowing 14 finance professionals and reviewing 40+ support tickets over three weeks, four main bottlenecks emerged. Cash was scattered across nested tables in 12+ currencies, forcing analysts to manually convert exchange rates to see how much money the company actually had, while finding currency risks in one screen and manually re-typing trade details into another created high anxiety around costly typing errors. Furthermore, trades over $250K needed CFO sign-off, but executives lacked the context to approve them quickly—causing 6-to-18-hour delays while currency markets moved—and the system spammed users with minor balance notifications while missing urgent currency rate drops.

"
		/>

		<Title
			title="3. The Strategy"
			content="Instead of just updating the visual style, I rebuilt the platform around a clear decision-making loop (Observe → Simulate → Execute → Verify). I created a live ledger that converts all global accounts into a single base currency (USD, EUR, or GBP) with one click, alongside an interactive risk simulator allowing analysts to test different hedging strategies and preview worst-case financial scenarios before committing money. Finally, I added automated rule-checks directly into the trade screen and built a mobile-friendly approval summary for executives to speed up sign-offs."
		/>

		<Title
			title="4. What I Redesigned"
			content="I overhauled three core areas of the platform to streamline daily workflows. First, the Cash Positioning Workspace merged 14 cluttered views into one dashboard showing total available cash, regional surpluses, and upcoming shortfalls, allowing teams to move money between subsidiaries in three clicks. Second, the FX Hedging Workbench connected unpaid invoices directly to live currency pricing so analysts could compare bank quotes side-by-side and execute batch trades safely. Third, the Audit Trail Portal created a permanent, tamper-proof log of every trade, automatically linking the original invoice, risk calculations, and executive sign-offs for easy auditing."
		/>

		<Title
			title="5. The Results"
			content="Rolled out across 28 enterprise clients over six months, the redesign delivered major operational wins. Daily cash reporting became 54% faster, saving treasury teams nearly two hours every morning, while automated trade execution jumped from 48% to 89% as built-in risk checks gave analysts the confidence to trade directly in the app. Additionally, active user seats increased by 31% as CFOs and controllers began logging in weekly, significantly reducing customer churn."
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
