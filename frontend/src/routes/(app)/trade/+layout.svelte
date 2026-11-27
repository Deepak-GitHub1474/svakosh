<script lang="ts">
	import type { Snippet } from 'svelte';
	import { onMount } from 'svelte';
	import { goto } from '$app/navigation';
	import { resolve } from '$app/paths';
	import { page } from '$app/state';
	import { BRAND } from '$lib/brand';
	import EmptyState from '$lib/components/EmptyState.svelte';
	import SvaKoshButton from '$lib/components/svakosh/SvaKoshButton.svelte';
	import SvaKoshLoader from '$lib/components/svakosh/SvaKoshLoader.svelte';
	import SvaKoshTabs from '$lib/components/svakosh/SvaKoshTabs.svelte';
	import { tradeAccounts } from '$lib/trade/accounts.svelte';
	import { orderUpdates } from '$lib/trade/live.svelte';
	import { TRADE_TABS, type TTradeRoute, EMPTY_STATE } from '$lib/trade/const';

	let { children }: { children: Snippet } = $props();

	const active = $derived<TTradeRoute>(
		TRADE_TABS.find((t) => page.url.pathname.startsWith(t.value))?.value ?? TRADE_TABS[0].value
	);
	const needsLogin = $derived(
		!!tradeAccounts.list.length && tradeAccounts.list.every((a) => !a.logged_in)
	);

	const title = $derived(TRADE_TABS.find((t) => t.value === active)?.label ?? 'Trade');

	$effect(() => {
		if (tradeAccounts.loaded && needsLogin) {
			goto(resolve('/broker/accounts'), { replaceState: true });
		}
	});

	onMount(() => {
		tradeAccounts.load();
		return orderUpdates.follow();
	});
</script>

<svelte:head>
	<title>{title} | {BRAND.name}</title>
</svelte:head>

<div class="text-foreground -mb-4 flex h-[calc(100dvh-4.25rem)] flex-col pt-2">
	<header class="mb-5 flex shrink-0 flex-wrap items-center justify-between gap-3">
		<div class="overflow-x-auto">
			<SvaKoshTabs
				tabs={TRADE_TABS}
				activeTab={active}
				onTabChange={(href: TTradeRoute) => goto(resolve(href))}
				class="border-primary/20 bg-primary-subtle w-fit"
			/>
		</div>
	</header>

	{#if !tradeAccounts.loaded || needsLogin}
		<div class="relative h-40"><SvaKoshLoader inline message="" /></div>
	{:else if tradeAccounts.error}
		<EmptyState
			class={EMPTY_STATE}
			title="Trading is not available right now"
			description={tradeAccounts.error}
		>
			<SvaKoshButton
				variant="solid"
				label="Retry"
				class="border-transparent"
				onclick={() => tradeAccounts.load()}
			/>
		</EmptyState>
	{:else if !tradeAccounts.list.length}
		<EmptyState
			class={EMPTY_STATE}
			title="No broker account linked"
			description="Link your broker account to see positions, holdings, orders and funds."
		>
			<SvaKoshButton
				variant="solid"
				label="Link account"
				href={resolve('/broker/accounts')}
				class="border-transparent"
			/>
		</EmptyState>
	{:else}
		<div class="flex min-h-0 flex-1 flex-col">{@render children()}</div>
	{/if}
</div>
