<script lang="ts">
	import Modal from '$lib/components/common/Modal.svelte';
	import type { NewsItem } from '$lib/services/dailyNews';

	export let show = false;
	export let items: NewsItem[] = [];
	export let error: string | null = null;

	const groupByCategory = (data: NewsItem[]) => {
		const grouped: Record<string, NewsItem[]> = {};
		for (const item of data) {
			if (!grouped[item.category]) grouped[item.category] = [];
			grouped[item.category].push(item);
		}
		return Object.entries(grouped);
	};
</script>

<Modal bind:show={show} size="md">
	<div class="p-4 sm:p-5 md:p-6 space-y-4">
		<div class="flex items-start justify-between gap-3">
			<div class="text-base md:text-lg font-semibold text-gray-900 dark:text-gray-50">오늘의 뉴스</div>
			<button
				type="button"
				class="shrink-0 rounded-full p-2 text-gray-500 hover:text-gray-800 hover:bg-gray-100 dark:text-gray-300 dark:hover:text-gray-100 dark:hover:bg-gray-800"
				aria-label="오늘의 뉴스 닫기"
				on:click={() => (show = false)}
			>
				<span class="block text-sm font-semibold leading-none">X</span>
			</button>
		</div>

		{#if error}
			<div class="text-sm text-gray-700 dark:text-gray-200 whitespace-pre-wrap">{error}</div>
		{:else}
			<div class="space-y-6">
				{#each groupByCategory(items) as [category, categoryItems]}
					<section class="space-y-3">
						<div class="text-sm md:text-base font-semibold text-gray-800 dark:text-gray-100">
							{category}
						</div>
						<div class="space-y-3">
							{#each categoryItems as item}
								<div class="rounded-xl border border-gray-200 dark:border-gray-800 bg-gray-50 dark:bg-gray-900/60 p-3 md:p-4 space-y-2 text-xs md:text-sm">
									<div class="font-medium text-gray-900 dark:text-gray-50">{item.title}</div>
									{#if item.date}
										<div class="text-[11px] md:text-xs text-gray-600 dark:text-gray-400">
											{item.date}
										</div>
									{/if}
									{#if item.url}
										<a
											class="text-[11px] md:text-xs text-blue-700 dark:text-blue-300 underline"
											href={item.url}
											target="_blank"
											rel="noreferrer"
										>
											원문 링크
										</a>
									{/if}
									{#if item.summary}
										<div class="leading-6 text-gray-800 dark:text-gray-200 whitespace-pre-wrap">
											{item.summary}
										</div>
									{/if}
								</div>
							{/each}
						</div>
					</section>
				{/each}
			</div>
		{/if}
	</div>
</Modal>
