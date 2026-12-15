<script lang="ts">
	import './layout.css';
	import favicon from '#lib/assets/favicon.svg';
	import type { LayoutProps } from './$types';
	import { resolve } from '$app/paths';
	import { page } from '$app/state';

	let { children }: LayoutProps = $props();

	let isHome = $derived(page.url.pathname === resolve('/'));
	let isAbout = $derived(page.url.pathname === resolve('/about'));
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
	<meta name="robots" content="index, follow" />
	<meta property="og:site_name" content="WebP Image Converter" />
	<meta property="og:type" content="website" />
</svelte:head>


<div class="flex min-h-screen flex-col bg-gray-50/70 text-gray-900">
	<header class="sticky top-0 z-40 border-b border-gray-200/80 bg-white/80 backdrop-blur-md">
		<nav class="mx-auto flex h-16 max-w-4xl items-center justify-between px-4">
			<a href={resolve('/')} class="group flex items-center gap-2.5 text-gray-900 transition">
				<div class="flex items-center gap-2">
					<span class="text-base font-bold tracking-tight">WebP Converter</span>
					<span
						class="hidden rounded-full bg-blue-50 px-2 py-0.5 text-[11px] font-semibold text-blue-600 ring-1 ring-inset ring-blue-600/15 sm:inline-block"
					>
						WASM
					</span>
				</div>
			</a>

			<div class="flex items-center gap-1.5">
				<a
					href={resolve('/')}
					aria-current={isHome ? 'page' : undefined}
					class="rounded-lg px-3.5 py-1.5 text-sm font-medium transition {isHome
						? 'bg-gray-900 text-white shadow-sm'
						: 'text-gray-600 hover:bg-gray-100 hover:text-gray-900'}"
				>
					Converter
				</a>
				<a
					href={resolve('/about')}
					aria-current={isAbout ? 'page' : undefined}
					class="rounded-lg px-3.5 py-1.5 text-sm font-medium transition {isAbout
						? 'bg-gray-900 text-white shadow-sm'
						: 'text-gray-600 hover:bg-gray-100 hover:text-gray-900'}"
				>
					About
				</a>
			</div>
		</nav>
	</header>

	<main class="flex-1">
		{@render children()}
	</main>
</div>
