<script setup lang="ts">
import { computed } from "vue";
import type { TabId } from "../types";
import { DATA, hasData } from "../store/data";
import {
    availableKeySizes,
    currentItem,
    currentLanguage,
    currentOutput,
    metaLine,
    outputAvailable,
    repoFolderName,
    repoUrl,
    selectKeySize,
    state,
    switchTab,
    toggleSidebar,
} from "../store/session";
import EmptyState from "./EmptyState.vue";
import OutputView from "./OutputView.vue";
import OverviewView from "./OverviewView.vue";
import SourceView from "./SourceView.vue";

const languageCount = DATA?.meta?.languageCount || DATA?.languages?.length || 0;
const implementationCount = DATA?.meta?.implementationCount || DATA?.implementations?.length || 0;

const siteDescription = `Rijndael/AES encryption in ${languageCount} languages and ${implementationCount} implementations at 128, 192 and 256 bits. Read the source, check the implementation details, and compare the verified console output.`;

const title = computed<string>(() =>
    currentItem.value ? currentItem.value.name + " Implementation" : "Select a language",
);

const repoLabel = computed<string>(() =>
    repoFolderName.value ? "View " + repoFolderName.value + " on GitHub" : "",
);

const facts = computed<{ label: string; value: string }[]>(() => {
    const item = currentItem.value;
    if (!item) {
        return [];
    }
    return [
        { label: "Language", value: item.name },
        { label: "Key size", value: item.keySize + "-bit" },
        { label: "Mode", value: item.mode },
        { label: "API", value: item.api },
    ];
});

function tabClass(tab: TabId): string {
    return "rounded px-2.5 py-1.5 text-xs font-medium transition " +
        (state.tab === tab ? "bg-mint-400 text-on-accent" : "text-fg-muted hover:text-fg");
}

function onKeySizeChange(event: Event): void {
    selectKeySize(Number((event.target as HTMLSelectElement).value));
}

function openOutput(): void {
    switchTab("output");
}
</script>

<template>
    <div class="flex min-h-0 min-w-0 flex-1 flex-col overflow-hidden">
        <header class="hidden shrink-0 items-end justify-between gap-5 border-b border-line/10 px-5 pb-4 pt-4 lg:flex">
            <div class="min-w-0">
                <h1 class="text-[27px] font-semibold leading-none tracking-[-0.03em] text-fg-strong">Rijndael Encryption</h1>
                <p class="mt-2 max-w-[66ch] text-xs leading-relaxed text-fg-muted">{{ siteDescription }}</p>
            </div>
            <label v-if="availableKeySizes.length" class="flex shrink-0 items-center gap-2 text-[11px] text-fg-dim">
                Key size
                <select :value="state.keySize" @change="onKeySizeChange"
                        class="rounded-md border border-line/10 bg-ink-950 px-2 py-1.5 text-[11px] text-fg-soft outline-none focus:border-accent/60">
                    <option v-for="size in availableKeySizes" :key="size" :value="size">{{ size }}-bit</option>
                </select>
            </label>
        </header>

        <div class="flex min-h-0 flex-1 flex-col overflow-hidden lg:flex-row">
            <main class="flex min-h-0 min-w-0 flex-1 flex-col overflow-y-auto px-3.5 py-3.5 pb-5 lg:overflow-hidden lg:px-4 lg:pb-4 lg:pt-4">
                <template v-if="hasData">
                    <section class="mb-3 lg:hidden">
                        <h1 class="text-[25px] font-semibold leading-[1.05] tracking-[-0.03em] text-fg-strong">Rijndael Encryption</h1>
                        <p class="mt-1.5 text-xs leading-relaxed text-fg-soft">{{ siteDescription }}</p>
                        <p class="micro mt-1.5 whitespace-pre-line text-fg-dim">{{ metaLine }}</p>
                    </section>

                    <section class="mb-3 rounded-lg border border-line/10 bg-ink-900 lg:hidden">
                        <div class="flex items-start justify-between gap-3 border-b border-line/10 px-3 py-2.5">
                            <div>
                                <span class="micro text-fg-dim">Implementation details</span>
                                <h2 class="mt-0.5 text-[15px] font-semibold leading-tight tracking-[-0.015em] text-fg-strong">{{ title }}</h2>
                            </div>
                            <button v-if="outputAvailable" type="button" @click="openOutput()" class="text-xs text-accent hover:underline">Open Output</button>
                        </div>
                        <dl class="grid grid-cols-2 gap-x-3 gap-y-2 px-3 py-2.5">
                            <div v-for="fact in facts" :key="fact.label">
                                <dt class="micro text-fg-dim">{{ fact.label }}</dt>
                                <dd class="mt-0.5 break-words text-xs text-fg-soft">{{ fact.value }}</dd>
                            </div>
                        </dl>
                        <div class="mx-3 mb-3 rounded-md border border-line/10 bg-ink-850 p-2.5">
                            <p class="micro text-fg-dim">Verified output</p>
                            <pre v-if="outputAvailable" class="mt-1.5 max-h-[120px] overflow-hidden whitespace-pre font-mono text-[10px] leading-relaxed text-accent/90"><code>{{ currentOutput }}</code></pre>
                            <p v-else class="mt-1.5 text-xs text-fg-muted">No verified output for this implementation.</p>
                        </div>
                    </section>

                    <section class="mb-3 lg:hidden">
                        <div class="flex items-end justify-between gap-2">
                            <div class="min-w-0">
                                <span class="micro text-fg-dim">Selected implementation</span>
                                <h2 class="mt-0.5 text-[17px] font-semibold leading-tight tracking-[-0.02em] text-fg-strong">{{ title }}</h2>
                                <div v-if="currentItem?.file" class="mt-1 break-all font-mono text-[10px] text-fg-muted">{{ currentItem.file }}</div>
                                <a v-if="repoUrl" :href="repoUrl" :title="repoUrl" target="_blank" rel="noopener"
                                   class="mt-1 inline-block text-[11px] text-accent hover:underline">{{ repoLabel }}</a>
                                <div v-if="currentItem" class="mt-1.5 flex flex-wrap gap-1.5">
                                    <span class="lang-tag" :title="currentLanguage?.name">{{ currentLanguage?.extension }}</span>
                                    <span class="micro rounded border border-line/10 px-1.5 py-0.5 text-fg-dim">{{ currentItem.category }}</span>
                                </div>
                            </div>
                            <a v-if="repoUrl" :href="repoUrl" target="_blank" rel="noopener" aria-label="View on GitHub"
                               class="flex h-11 w-11 shrink-0 items-center justify-center rounded-md border border-line/10 bg-ink-900 text-fg-muted hover:border-accent/40 hover:text-accent">
                                <svg class="h-4 w-4" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M9 19c-4.3 1.4 -4.3 -2.5 -6 -3m12 5v-3.5c0 -1 .1 -1.4 -.5 -2c2.8 -.3 5.5 -1.4 5.5 -6a4.6 4.6 0 0 0 -1.3 -3.2a4.2 4.2 0 0 0 -.1 -3.2s-1.1 -.3 -3.5 1.3a12.3 12.3 0 0 0 -6.2 0c-2.4 -1.6 -3.5 -1.3 -3.5 -1.3a4.2 4.2 0 0 0 -.1 3.2a4.6 4.6 0 0 0 -1.3 3.2c0 4.6 2.7 5.7 5.5 6c-.6 .6 -.6 1.2 -.5 2v3.5" /></svg>
                            </a>
                        </div>
                        <label v-if="availableKeySizes.length" class="mt-2 flex min-h-11 items-center gap-2 text-[11px] text-fg-dim">
                            Key size
                            <select :value="state.keySize" @change="onKeySizeChange"
                                    class="min-h-11 flex-1 rounded-md border border-line/10 bg-ink-950 px-2 py-1.5 text-[11px] text-fg-soft outline-none focus:border-accent/60">
                                <option v-for="size in availableKeySizes" :key="size" :value="size">{{ size }}-bit</option>
                            </select>
                        </label>
                        <div class="mt-2.5 flex gap-1 rounded-md border border-line/10 bg-ink-950 p-1">
                            <button type="button" @click="switchTab('code')" :class="[tabClass('code'), 'min-h-11 flex-1']">Source Code</button>
                            <button type="button" @click="switchTab('overview')" :class="[tabClass('overview'), 'min-h-11 flex-1']">Overview</button>
                            <button v-if="outputAvailable" type="button" @click="switchTab('output')" :class="[tabClass('output'), 'min-h-11 flex-1']">Output</button>
                        </div>
                    </section>

                    <section class="flex min-h-[420px] min-w-0 flex-col rounded-lg border border-line/10 bg-ink-900 p-3 lg:hidden">
                        <SourceView v-if="state.tab === 'code'" />
                        <OverviewView v-else-if="state.tab === 'overview'" />
                        <OutputView v-else />
                    </section>

                    <section class="hidden min-h-0 flex-1 flex-col overflow-hidden rounded-lg border border-line/10 bg-ink-900 lg:flex">
                        <div class="flex shrink-0 flex-wrap items-end justify-between gap-3 border-b border-line/10 px-3.5 py-3">
                            <div class="min-w-0">
                                <span class="micro text-fg-dim">Selected implementation</span>
                                <h2 class="mt-0.5 text-[17px] font-semibold leading-tight tracking-[-0.015em] text-fg-strong">{{ title }}</h2>
                                <div v-if="currentItem?.file" class="mt-0.5 break-all font-mono text-[10px] text-fg-muted">
                                    {{ currentItem.file }}
                                    <span v-if="repoUrl"> · <a :href="repoUrl" :title="repoUrl" target="_blank" rel="noopener" class="text-accent hover:underline">{{ repoLabel }}</a></span>
                                </div>
                                <div v-if="currentItem" class="mt-1.5 flex flex-wrap gap-1.5">
                                    <span class="lang-tag" :title="currentLanguage?.name">{{ currentLanguage?.extension }}</span>
                                    <span class="micro rounded border border-line/10 px-1.5 py-0.5 text-fg-dim">{{ currentItem.category }}</span>
                                </div>
                            </div>
                            <div class="flex flex-wrap gap-1 rounded-md border border-line/10 bg-ink-950 p-1">
                                <button type="button" @click="switchTab('code')" :class="tabClass('code')">Source Code</button>
                                <button type="button" @click="switchTab('overview')" :class="tabClass('overview')">Overview</button>
                                <button v-if="outputAvailable" type="button" @click="switchTab('output')" :class="tabClass('output')">Output</button>
                            </div>
                        </div>
                        <div class="flex min-h-0 flex-1 flex-col p-3">
                            <SourceView v-if="state.tab === 'code'" />
                            <OverviewView v-else-if="state.tab === 'overview'" />
                            <OutputView v-else />
                        </div>
                    </section>
                </template>
                <EmptyState v-else />
            </main>

            <aside class="hidden w-[346px] shrink-0 flex-col gap-4 overflow-y-auto px-4 pb-4 pt-4 lg:flex">
                <section class="rounded-lg border border-line/10 bg-ink-900">
                    <div class="flex items-start justify-between gap-3 border-b border-line/10 px-3.5 py-3">
                        <div>
                            <span class="micro text-fg-dim">Selected implementation</span>
                            <h2 class="mt-0.5 text-[15px] font-semibold leading-tight tracking-[-0.015em] text-fg-strong">Implementation details</h2>
                        </div>
                    </div>
                    <dl class="divide-y divide-line/10">
                        <div v-for="fact in facts" :key="fact.label" class="flex items-baseline justify-between gap-3 px-3.5 py-2.5">
                            <dt class="micro text-fg-dim">{{ fact.label }}</dt>
                            <dd class="break-words text-right text-xs text-fg-soft">{{ fact.value }}</dd>
                        </div>
                    </dl>
                </section>
                <section class="rounded-lg border border-line/10 bg-ink-900">
                    <div class="flex items-start justify-between gap-3 border-b border-line/10 px-3.5 py-3">
                        <div>
                            <span class="micro text-fg-dim">Verified output</span>
                            <h2 class="mt-0.5 text-[15px] font-semibold leading-tight tracking-[-0.015em] text-fg-strong">Console output</h2>
                        </div>
                        <span v-if="currentItem" class="micro shrink-0 text-fg-dim">{{ currentItem.keySize }}-bit</span>
                    </div>
                    <pre v-if="outputAvailable" class="max-h-[196px] overflow-hidden whitespace-pre rounded-b-lg bg-ink-850 px-3.5 py-3 font-mono text-[11px] leading-relaxed text-accent/90"><code>{{ currentOutput }}</code></pre>
                    <p v-else class="px-3.5 py-3 text-xs text-fg-muted">No verified output for this implementation.</p>
                </section>
            </aside>
        </div>

        <footer class="flex h-[68px] shrink-0 items-center gap-2 border-t border-line/10 bg-ink-900 px-3 lg:hidden">
            <button type="button" @click="toggleSidebar()"
                    class="flex h-12 min-w-0 flex-1 items-center justify-center rounded-md bg-mint-400 px-2 text-center text-[11px] font-semibold leading-tight text-on-accent transition hover:bg-mint-500">
                Browse {{ languageCount }} languages · {{ implementationCount }} implementations
            </button>
            <button v-if="outputAvailable" type="button" @click="openOutput()" title="View verified output" aria-label="View verified output"
                    class="flex h-12 shrink-0 items-center justify-center rounded-md border border-line/10 bg-ink-950 px-3.5 text-xs font-medium text-fg-soft transition hover:border-accent/40 hover:text-accent">
                Output
            </button>
        </footer>
    </div>
</template>
