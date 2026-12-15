<script lang="ts">
	import { onMount, onDestroy } from 'svelte';
	import { zipSync } from 'fflate';
	import type {
		ConvertRequest,
		ConvertResponse,
		ResizeMode,
		ResizeOptions
	} from '#lib/workers/webp.worker.ts';

	const SITE_URL = 'https://your-site.netlify.app';
	const PAGE_TITLE = 'WebP Image Converter — Free, Private & Instant Browser Tool';
	const PAGE_DESCRIPTION =
		'Convert JPG, PNG, AVIF, and WebP images to optimized WebP locally in your browser using WebAssembly. Batch convert, resize, and download ZIP with 100% privacy and zero server uploads.';

	const webAppSchema = {
		'@context': 'https://schema.org',
		'@type': 'WebApplication',
		name: 'WebP Image Converter',
		url: SITE_URL,
		description: PAGE_DESCRIPTION,
		applicationCategory: 'MultimediaApplication',
		operatingSystem: 'Any',
		browserRequirements: 'Requires a modern browser with WebAssembly and Web Workers support',
		offers: {
			'@type': 'Offer',
			price: '0',
			priceCurrency: 'USD'
		},
		featureList: [
			'100% client-side image conversion via WebAssembly (libwebp)',
			'Zero server uploads for complete file privacy',
			'Batch conversion for JPG, PNG, AVIF, and WebP',
			'Adjustable compression quality (1% to 100%)',
			'Precision resizing by percentage or custom pixel dimensions with aspect-ratio lock',
			'One-click batch ZIP archive download'
		]
	};


	interface ConversionItem {
		id: string;
		originalFile: File;
		originalName: string;
		originalSize: number;
		status: 'processing' | 'done' | 'error';
		webpBlob?: Blob;
		webpUrl?: string;
		webpSize?: number;
		dimensions?: string;
		isResized?: boolean;
		error?: string;
	}

	let worker: Worker | null = null;
	let quality = $state(80);

	// Detail Resize States
	let resizeMode = $state<ResizeMode>('none');
	let resizePercentage = $state<number>(50);
	let targetWidth = $state<number | ''>('');
	let targetHeight = $state<number | ''>('');
	let maintainAspectRatio = $state(true);
	let preventUpscale = $state(true);

	let isDragging = $state(false);
	let items = $state<ConversionItem[]>([]);

	let completedItems = $derived(items.filter((item) => item.status === 'done' && item.webpBlob));

	onMount(() => {
		worker = new Worker(new URL('../lib/workers/webp.worker.ts', import.meta.url), {
			type: 'module'
		});

		worker.onmessage = (e: MessageEvent<ConvertResponse>) => {
			const { id, buffer, originalWidth, originalHeight, width, height, error } = e.data;
			const index = items.findIndex((item) => item.id === id);
			if (index === -1) return;

			if (items[index].webpUrl) {
				URL.revokeObjectURL(items[index].webpUrl);
			}

			if (error || !buffer) {
				items[index] = {
					...items[index],
					status: 'error',
					error: error ?? 'Conversion failed'
				};
				return;
			}

			const blob = new Blob([buffer], { type: 'image/webp' });
			const url = URL.createObjectURL(blob);
			const resized = originalWidth !== width || originalHeight !== height;

			items[index] = {
				...items[index],
				status: 'done',
				webpBlob: blob,
				webpUrl: url,
				webpSize: blob.size,
				isResized: resized,
				dimensions: resized
					? `${originalWidth}×${originalHeight} → ${width}×${height} px`
					: `${width} × ${height} px`,
				error: undefined
			};
		};
	});

	onDestroy(() => {
		worker?.terminate();
		items.forEach((item) => {
			if (item.webpUrl) URL.revokeObjectURL(item.webpUrl);
		});
	});

	function buildResizePayload(): ResizeOptions {
		// Structure plain (non-reactive) objects so they can be safely sent via Worker `postMessage`
		return {
			mode: resizeMode,
			percentage: typeof resizePercentage === 'number' ? resizePercentage : 100,
			width: typeof targetWidth === 'number' && targetWidth > 0 ? targetWidth : undefined,
			height: typeof targetHeight === 'number' && targetHeight > 0 ? targetHeight : undefined,
			maintainAspectRatio,
			preventUpscale
		};
	}

	function enqueueFile(file: File, existingId?: string) {
		if (!worker || !file.type.startsWith('image/')) return;

		const id = existingId ?? crypto.randomUUID();
		const payload: ConvertRequest = {
			id,
			file,
			quality,
			resize: buildResizePayload()
		};

		if (existingId) {
			const idx = items.findIndex((i) => i.id === existingId);
			if (idx !== -1) items[idx].status = 'processing';
		} else {
			items.push({
				id,
				originalFile: file,
				originalName: file.name,
				originalSize: file.size,
				status: 'processing'
			});
		}

		worker.postMessage(payload);
	}

	function handleFiles(fileList: FileList | null) {
		if (!fileList) return;
		for (const file of Array.from(fileList)) {
			enqueueFile(file);
		}
	}

	function reprocessAll() {
		for (const item of items) {
			enqueueFile(item.originalFile, item.id);
		}
	}

	function clearAll() {
		items.forEach((item) => {
			if (item.webpUrl) URL.revokeObjectURL(item.webpUrl);
		});
		items = [];
	}

	function toWebpFilename(originalName: string): string {
		const base = originalName.replace(/\.[^/.]+$/, '');
		return `${base}.webp`;
	}

	async function downloadAllZip() {
		if (completedItems.length === 0) return;

		const zipEntries: Record<string, Uint8Array> = {};
		const usedNames: string[] = [];

		for (const item of completedItems) {
			if (!item.webpBlob) continue;

			let filename = toWebpFilename(item.originalName);
			let counter = 1;
			while (usedNames.includes(filename)) {
				const base = item.originalName.replace(/\.[^/.]+$/, '');
				filename = `${base} (${counter}).webp`;
				counter++;
			}
			usedNames.push(filename);

			const arrayBuffer = await item.webpBlob.arrayBuffer();
			zipEntries[filename] = new Uint8Array(arrayBuffer);
		}

		const zipped = zipSync(zipEntries, { level: 0 });
		const zipBlob = new Blob([new Uint8Array(zipped)], { type: 'application/zip' });
		const url = URL.createObjectURL(zipBlob);

		const a = document.createElement('a');
		a.href = url;
		a.download = `webp-converted-${Date.now()}.zip`;
		a.click();
		URL.revokeObjectURL(url);
	}

	function formatBytes(bytes: number): string {
		if (bytes === 0) return '0 B';
		const k = 1024;
		const sizes = ['B', 'KB', 'MB'];
		const i = Math.floor(Math.log(bytes) / Math.log(k));
		return `${(bytes / Math.pow(k, i)).toFixed(1)} ${sizes[i]}`;
	}

	function calcSavings(before: number, after?: number): string {
		if (!after) return '0%';
		const diff = ((before - after) / before) * 100;
		return diff >= 0 ? `-${diff.toFixed(0)}%` : `+${Math.abs(diff).toFixed(0)}%`;
	}
</script>

<svelte:head>
	<title>{PAGE_TITLE}</title>
	<meta name="description" content={PAGE_DESCRIPTION} />
	<link rel="canonical" href={`${SITE_URL}/`} />

	<!-- Open Graph / Social Media -->
	<meta property="og:title" content={PAGE_TITLE} />
	<meta property="og:description" content={PAGE_DESCRIPTION} />
	<meta property="og:url" content={`${SITE_URL}/`} />
	<meta property="og:image" content={`${SITE_URL}/og-image.png`} />

	<!-- Twitter Card -->
	<meta name="twitter:card" content="summary_large_image" />
	<meta name="twitter:title" content={PAGE_TITLE} />
	<meta name="twitter:description" content={PAGE_DESCRIPTION} />
	<meta name="twitter:image" content={`${SITE_URL}/og-image.png`} />

	<!-- Structured Data (JSON-LD) -->
	<!-- eslint-disable-next-line svelte/no-at-html-tags -->
	{@html `<script type="application/ld+json">${JSON.stringify(webAppSchema)}</script>`}
</svelte:head>

<div class="mx-auto max-w-4xl px-4 py-10">
	<header class="mb-8 text-center">
		<h1 class="text-3xl font-bold tracking-tight text-gray-900">WebP Image Converter</h1>
		<p class="mt-2 text-sm text-gray-600">
			Convert images instantly for your light web project needs in your-own browser using WebAssembly. 100% private with no server uploads.
		</p>
	</header>

	<!-- Settings Panel -->
	<div class="mb-6 rounded-xl border border-gray-200 bg-white p-5 shadow-sm">
		<div class="grid grid-cols-1 gap-5 sm:grid-cols-12 sm:items-end">
			<!-- Compression Quality -->
			<div class="sm:col-span-5">
				<div class="mb-1.5 flex items-center justify-between text-sm font-medium text-gray-700">
					<label for="quality">Compression Quality</label>
					<div class="flex items-center gap-1.5">
						{#each [65, 80, 90] as preset (preset)}
							<button
								type="button"
                                style="cursor: pointer;"
								onclick={() => (quality = preset)}
								class="rounded px-1.5 py-0.5 text-xs transition {quality === preset
									? 'bg-blue-100 font-semibold text-blue-700'
									: 'bg-gray-100 text-gray-600 hover:bg-gray-200'}"
							>
								{preset}%
							</button>
						{/each}
					</div>
				</div>
                <div class="flex items-center gap-1">
                    <input
                        id="quality"
                        type="range"
                        min="1"
                        max="100"
                        bind:value={quality}
                        class="h-2 w-full cursor-pointer appearance-none rounded-lg bg-gray-200 accent-blue-600"
                    />
                    <span class="ml-1 font-semibold text-xl text-blue-600 w-9">{quality}%</span>
                </div>
			</div>

			<!-- Resize Mode Selector -->
			<div class="sm:col-span-4">
				<label for="resizeMode" class="mb-1.5 block text-sm font-medium text-gray-700">
					Resize Options
				</label>
				<select
					id="resizeMode"
					bind:value={resizeMode}
					class="w-full rounded-lg border border-gray-300 bg-white px-3 py-1.5 text-sm text-gray-800 focus:border-blue-500 focus:outline-none"
				>
					<option value="none">Original Size (No Resize)</option>
					<option value="percentage">By Percentage (%)</option>
					<option value="dimensions">Custom Dimensions (px)</option>
				</select>
			</div>

			<!-- Reapply Button -->
			<div class="sm:col-span-3">
				<button
					type="button"
					disabled={items.length === 0}
					onclick={reprocessAll}
					class="w-full rounded-lg bg-gray-900 px-4 py-2 text-sm font-medium text-white transition hover:bg-gray-800 disabled:cursor-not-allowed disabled:opacity-40"
				>
					Reapply Settings
				</button>
			</div>
		</div>

		<!-- Expanded Resize Controls -->
		{#if resizeMode !== 'none'}
			<div class="mt-4 border-t border-gray-100 pt-4">
				{#if resizeMode === 'percentage'}
					<div class="flex flex-col gap-3 sm:flex-row sm:items-center sm:justify-between">
						<div class="flex flex-wrap items-center gap-3">
							<label for="percentage" class="text-sm font-medium text-gray-700">Scale:</label>
							<div class="flex items-center gap-1.5">
								<input
									id="percentage"
									type="number"
									min="1"
									max="200"
									bind:value={resizePercentage}
									class="w-20 rounded-lg border border-gray-300 px-2.5 py-1 text-sm focus:border-blue-500 focus:outline-none"
								/>
								<span class="text-sm text-gray-500">%</span>
							</div>
							<div class="flex gap-1.5">
								{#each [25, 50, 75] as pct (pct)}
									<button
										type="button"
										onclick={() => (resizePercentage = pct)}
										class="rounded-md border px-2.5 py-1 text-xs font-medium transition {resizePercentage === pct
											? 'border-blue-500 bg-blue-50 text-blue-700'
											: 'border-gray-200 text-gray-600 hover:bg-gray-50'}"
									>
										{pct}%
									</button>
								{/each}
							</div>
						</div>
					</div>
				{:else if resizeMode === 'dimensions'}
					<div class="flex flex-col gap-3 sm:flex-row sm:flex-wrap sm:items-center sm:justify-between">
						<div class="flex flex-wrap items-center gap-2.5">
							<div class="flex items-center gap-1.5">
								<label for="targetWidth" class="text-xs font-medium text-gray-600">Width</label>
								<input
									id="targetWidth"
									type="number"
									min="1"
									placeholder="Auto"
									bind:value={targetWidth}
									class="w-24 rounded-lg border border-gray-300 px-2.5 py-1 text-sm focus:border-blue-500 focus:outline-none"
								/>
							</div>

							<span class="text-gray-400">×</span>

							<div class="flex items-center gap-1.5">
								<label for="targetHeight" class="text-xs font-medium text-gray-600">Height</label>
								<input
									id="targetHeight"
									type="number"
									min="1"
									placeholder="Auto"
									bind:value={targetHeight}
									class="w-24 rounded-lg border border-gray-300 px-2.5 py-1 text-sm focus:border-blue-500 focus:outline-none"
								/>
							</div>

							<span class="text-xs text-gray-500">px</span>

							<!-- Quick Width Presets -->
							<div class="flex gap-1.5 pl-1">
								{#each [{ label: 'HD (1280)', w: 1280 }, { label: 'FHD (1920)', w: 1920 }] as preset (preset.w)}
									<button
										type="button"
										onclick={() => {
											targetWidth = preset.w;
											targetHeight = '';
											maintainAspectRatio = true;
										}}
										class="rounded-md border px-2 py-1 text-xs font-medium transition {targetWidth === preset.w && targetHeight === ''
											? 'border-blue-500 bg-blue-50 text-blue-700'
											: 'border-gray-200 text-gray-600 hover:bg-gray-50'}"
									>
										{preset.label}
									</button>
								{/each}
							</div>
						</div>

						<label class="flex cursor-pointer items-center gap-2 text-xs font-medium text-gray-700 select-none">
							<input
								type="checkbox"
								bind:checked={maintainAspectRatio}
								class="h-4 w-4 rounded border-gray-300 text-blue-600 focus:ring-blue-500"
							/>
							Keep aspect ratio
						</label>
					</div>
				{/if}

				<!-- Common Upscale Protection -->
				<div class="mt-3 flex items-center justify-between border-t border-gray-100 pt-2.5">
					<label class="flex cursor-pointer items-center gap-2 text-xs text-gray-600 select-none">
						<input
							type="checkbox"
							bind:checked={preventUpscale}
							class="h-4 w-4 rounded border-gray-300 text-blue-600 focus:ring-blue-500"
						/>
						Do not enlarge smaller images (prevent upscaling)
					</label>
					{#if resizeMode === 'dimensions' && maintainAspectRatio && targetWidth && targetHeight}
						<span class="text-xs text-gray-400">Fits proportionally within {targetWidth}×{targetHeight} px</span>
					{/if}
				</div>
			</div>
		{/if}
	</div>

	<!-- Drag & Drop Area -->
	<label
		ondragover={(e) => {
			e.preventDefault();
			isDragging = true;
		}}
		ondragleave={() => (isDragging = false)}
		ondrop={(e) => {
			e.preventDefault();
			isDragging = false;
			handleFiles(e.dataTransfer?.files ?? null);
		}}
		class="flex cursor-pointer flex-col items-center justify-center rounded-2xl border-2 border-dashed p-10 text-center transition {isDragging
			? 'border-blue-500 bg-blue-50'
			: 'border-gray-300 bg-gray-50 hover:border-gray-400 hover:bg-gray-100'}"
	>
		<input
			type="file"
			accept="image/png, image/jpeg, image/webp, image/avif"
			multiple
			class="hidden"
			onchange={(e) => handleFiles(e.currentTarget.files)}
		/>
		<p class="text-base font-semibold text-gray-800">
			Drag & drop images here, or click to select files
		</p>
		<p class="mt-1 text-xs text-gray-500">Supports JPG, PNG, AVIF, and WebP (batch upload supported)</p>
	</label>

	<!-- Conversion Results List -->
	{#if items.length > 0}
		<div class="mt-8">
			<div class="mb-4 flex flex-wrap items-center justify-between gap-2">
				<h2 class="text-lg font-semibold text-gray-800">
					Conversion Results ({completedItems.length}/{items.length})
				</h2>
				<div class="flex gap-2">
					<button
						type="button"
						onclick={clearAll}
						class="rounded-lg border border-gray-300 px-3 py-1.5 text-sm font-medium text-gray-700 hover:bg-gray-100"
					>
						Clear All
					</button>
					{#if completedItems.length > 1}
						<button
							type="button"
							onclick={downloadAllZip}
							class="rounded-lg bg-blue-600 px-4 py-1.5 text-sm font-medium text-white shadow-sm hover:bg-blue-700"
						>
							Download All (.ZIP)
						</button>
					{/if}
				</div>
			</div>

			<div class="space-y-3">
				{#each items as item (item.id)}
					<div class="flex flex-col justify-between gap-4 rounded-xl border border-gray-200 bg-white p-4 shadow-sm sm:flex-row sm:items-center">
						<div class="min-w-0 flex-1">
							<p class="truncate font-medium text-gray-900">{item.originalName}</p>
							<div class="mt-1 flex flex-wrap items-center gap-2 text-xs text-gray-500">
								<span>Original: {formatBytes(item.originalSize)}</span>
								{#if item.status === 'done' && item.webpSize}
									<span>→</span>
									<span class="font-semibold text-gray-800">WebP: {formatBytes(item.webpSize)}</span>
									<span class="rounded-full bg-green-100 px-2 py-0.5 font-semibold text-green-700">
										{calcSavings(item.originalSize, item.webpSize)}
									</span>
									<span class={item.isResized ? 'font-medium text-blue-600' : ''}>
										({item.dimensions})
									</span>
								{/if}
							</div>
						</div>

						<div class="flex items-center gap-3">
							{#if item.status === 'processing'}
								<span class="text-sm font-medium text-blue-600">Converting...</span>
							{:else if item.status === 'error'}
								<span class="text-sm text-red-600">{item.error}</span>
							{:else if item.status === 'done' && item.webpUrl}
								<!-- eslint-disable-next-line svelte/no-navigation-without-resolve -->
								<a
									href={item.webpUrl}
									download={toWebpFilename(item.originalName)}
									class="rounded-lg bg-gray-900 px-3.5 py-1.5 text-sm font-medium text-white hover:bg-gray-800"
								>
									Download WebP
								</a>
							{/if}
						</div>
					</div>
				{/each}
			</div>
		</div>
	{/if}
</div>
