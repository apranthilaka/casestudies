<script>
	import { fly } from 'svelte/transition';
	import PurchaseCard from './components/PurchaseCard.svelte';
	import Title from '#lib/components/Title.svelte';
	import Heading from '#lib/components/Heading.svelte';

	let animationState = $state(false);

	$effect(() => {
		animationState = true;
	});

	let productCardDetails = $state([
		{
			imageUrl:
				'https://images.unsplash.com/photo-1718382341267-aef8a9e4ecef?q=80&w=2612&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D',
			productType: 'Over-ear wireless headphones',
			productTitle: 'Apple AirPods Max',
			productDescription:
				'Premium over-ear headphones with active noise cancellation, Transparency mode, and Spatial Audio. ',
			productPrice: '$549.00'
		},
		{
			imageUrl:
				'https://plus.unsplash.com/premium_photo-1682148393028-d43b5782c9fc?q=80&w=2670&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D',
			productType: 'Electronics · Smartphone',
			productTitle: 'Google Pixel 9',
			productDescription:
				'A feature-rich smartphone with an advanced camera system, bright display, and all-day battery life.',
			productPrice: '$799.00'
		},

		{
			imageUrl:
				'https://images.unsplash.com/photo-1600185365483-26d7a4cc7519?q=80&w=2650&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D',
			productType: 'Running shoes',
			productTitle: 'Nike Air Zoom Pegasus',
			productDescription:
				'Lightweight running shoes with responsive cushioning and a breathable mesh, ideal for everyday use.',
			productPrice: '$130.00'
		}
	]);
</script>

{#if animationState}
	<main in:fly={{ y: 50, duration: 700 }} class="flex h-auto w-full max-w-360 flex-col gap-20 p-1">
		<Heading
			heading="StackStore UX Revamp"
			content="StackStore UX Revamp As part of a recent UX initiative, I collaborated with a local e-commerce platform to audit the existing experience and solve critical usability bottlenecks. This case study highlights key friction points discovered during the audit and details the targeted design solutions implemented to optimize the overall user journey."
		/>

		<Title
			title="1. The Context"
			content="StackStore is a growing Sri Lankan online retail marketplace catering to diverse shopper segments across multiple product categories. Over a focused UX initiative, I led the end-to-end product design and visual direction of the platform from start to finish—auditing the existing shopping experience, defining a refreshed brand identity, and designing a scalable, persona-driven interface to help local shoppers browse, compare, and purchase products without friction."
		/>

		<div class="flex w-full flex-col gap-5">
			<div
				class="grid auto-rows-150 grid-cols-[repeat(auto-fit,minmax(400px,1fr))] gap-5 rounded-lg border border-neutral-200 p-4 dark:border-zinc-700 dark:bg-zinc-950"
			>
				{#each productCardDetails as cardDetails, index (cardDetails.productTitle)}
					{@render simpleProductCard({
						imageUrl: cardDetails.imageUrl,
						productType: cardDetails.productType,
						productTitle: cardDetails.productTitle,
						productDescription: cardDetails.productDescription,
						productPrice: cardDetails.productPrice,
						index
					})}
				{/each}
			</div>

			<!-- <div
				class="grid auto-rows-150 grid-cols-[repeat(auto-fit,minmax(400px,1fr))] gap-5 rounded-lg border border-slate-300 bg-white px-8 py-9 dark:border-zinc-700 dark:bg-zinc-950"
			>
				<PurchaseCard />
			</div> -->
		</div>

		<Title
			title="2. The Problems"
			content="Through a comprehensive UX audit and user research across distinct customer segments, I uncovered three major bottlenecks holding back engagement and conversion. First, product cards across the site were overcrowded with every possible piece of metadata and action button at once, causing heavy cognitive overload and slowing down browsing decisions. Second, the platform relied on a rigid, one-size-fits-all listing layout that failed to serve the vastly different needs of diverse buyer personas across specialized product categories. Third, an inconsistent visual language and outdated brand presentation lacked the clarity and polish needed to build strong shopper trust."
		/>

		<Title
			title="3. The Strategy"
			content="Starting from the ground up, I anchored the project in progressive disclosure, persona-driven architecture, and cohesive brand storytelling. Before executing the core interface, I ran collaborative brand exploration sessions to establish a clean, modern visual direction and design system. From there, my strategy focused on adapting interface density to each stage of the buyer's journey—showing only what is needed at each step—while tailoring category layouts to match the exact decision-making criteria of distinct user personas."
		/>

		<Title
			title="4. What I Designed"
			content="
      I delivered a complete end-to-end product design system spanning brand identity, adaptive components, and specialized category experiences. First, I designed dynamic, stage-aware product cards that strip away visual clutter by displaying only the specific information and actions relevant to the user's current step in the flow. Second, after mapping out four distinct buyer personas through user research, I created four tailored product card and category listing variations—ensuring each customer segment saw the exact specifications, pricing cues, and utility details they cared about most. Third, I unified the platform under a refreshed visual identity with consistent typography, spacing, and UI tokens."
		/>

		<Title
			title="5. The Results"
			content="Following the rollout of the revamped StackStore experience, the platform achieved markedly faster product discovery and stronger engagement across customer segments. Simplifying entry points and reducing card clutter significantly lowered bounce rates on category pages, while persona-tailored listings improved product comparison speed and drove higher add-to-cart conversions across both desktop and mobile shoppers."
		/>
	</main>
{/if}

{#snippet simpleProductCard({
	imageUrl,
	productType,
	productTitle,
	productDescription,
	productPrice,
	index = 0
})}
	<div
		in:fly|global={{ y: 50, duration: 500, delay: 100 + index * 150 }}
		class="flex h-full flex-col justify-center overflow-hidden rounded-lg bg-white shadow-sm dark:bg-neutral-900"
	>
		<!-- image container  -->
		<div
			class="h-full w-full bg-cover bg-center bg-no-repeat"
			style:background-image="url('{imageUrl}')"
		></div>
		<!-- image container  -->

		<!-- data container  -->
		<div class="flex flex-col gap-2 px-8 py-7">
			<div class="flex flex-col gap-1">
				<div class="font-mono text-xs text-neutral-400 dark:text-zinc-400">{productType}</div>
				<div class="text-lg font-semibold text-neutral-950 dark:text-zinc-100">{productTitle}</div>
			</div>
			<div class="text-base text-neutral-500 dark:text-zinc-400">{productDescription}</div>
			<!-- <div>Selects</div> -->
			<div class="mt-2 flex flex-row items-center justify-between">
				<div class="font-mono text-2xl font-bold text-neutral-950 dark:text-zinc-100">
					{productPrice}
				</div>

				<button
					class="flex h-10 items-center justify-center rounded-md bg-neutral-100 px-5 text-sm text-[13px] font-semibold text-neutral-950 uppercase shadow-sm transition-all delay-75 hover:bg-neutral-950 hover:text-white dark:border-zinc-700 dark:bg-zinc-900 dark:text-zinc-50 hover:dark:text-zinc-50"
				>
					Add to basket
				</button>
			</div>
		</div>
	</div>
{/snippet}
