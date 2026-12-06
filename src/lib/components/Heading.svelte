<script>
	let { heading, content } = $props();
</script>

<div class="w-full max-w-[1000px]">
	<p class="text-5xl leading-15 font-semibold text-neutral-950 dark:text-neutral-100">
		{heading}
	</p>

	<p class="mt-5 text-3xl leading-11 text-neutral-500 dark:text-neutral-400">
		{content}
	</p>
</div>
