<script setup lang="ts">
import { DATA, repoHomeUrl } from "../store/data";
import { entryUrl, metaLine } from "../store/session";

const languageCount = DATA?.meta?.languageCount || DATA?.languages?.length || 0;
const implementationCount = DATA?.meta?.implementationCount || DATA?.implementations?.length || 0;
const sample = DATA?.implementations?.[0];
const description = `Rijndael/AES encryption in ${languageCount} languages and ${implementationCount} implementations at 128, 192 and 256 bits. Read the source, check the overview, or view the verified output.`;
const outputPreview = (sample?.output || "").split("\n").slice(0, 5).join("\n");
</script>

<template>
    <main class="min-h-0 flex-1 overflow-y-auto">
        <div class="mx-auto flex w-full max-w-[1180px] flex-col gap-8 px-5 py-9 lg:grid lg:grid-cols-[minmax(0,1fr)_380px] lg:items-start lg:gap-12 lg:px-8 lg:py-16">
            <section class="min-w-0">
                <h1 class="text-[42px] font-semibold leading-[1.0] tracking-[-0.04em] text-fg-strong lg:text-[58px]">Rijndael Encryption</h1>
                <p class="mt-4 max-w-[54ch] text-sm leading-relaxed text-fg-soft lg:text-base">{{ description }}</p>
                <p class="micro mt-3 whitespace-pre-line text-fg-dim">{{ metaLine }}</p>
                <div class="mt-7 flex flex-wrap items-center gap-3">
                    <a :href="entryUrl" class="inline-flex h-12 items-center justify-center rounded-md bg-mint-400 px-5 text-sm font-semibold text-on-accent transition hover:bg-mint-500">Open the showcase</a>
                    <a :href="repoHomeUrl()" target="_blank" rel="noopener"
                       class="inline-flex h-12 items-center justify-center rounded-md border border-line/10 bg-ink-900 px-4 text-sm text-fg-soft transition hover:border-accent/40 hover:text-accent">View source on GitHub</a>
                </div>
            </section>
            <section v-if="sample" class="rounded-lg border border-line/10 bg-ink-900">
                <div class="border-b border-line/10 px-4 py-3">
                    <span class="micro text-fg-dim">Implementation details</span>
                    <h2 class="mt-0.5 text-[16px] font-semibold leading-tight tracking-[-0.015em] text-fg-strong">{{ sample.name }} · {{ sample.keySize }}-bit</h2>
                    <div class="mt-1 text-[11px] text-fg-muted">{{ sample.api }} · {{ sample.mode }}</div>
                </div>
                <div class="px-4 pb-2.5 pt-3 text-[11px] text-fg-muted">Verified output</div>
                <pre class="mx-4 mb-4 max-h-[190px] overflow-hidden whitespace-pre rounded-md border border-line/10 bg-ink-850 px-3 py-2.5 font-mono text-[11px] leading-relaxed text-accent/90"><code>{{ outputPreview }}</code></pre>
            </section>
        </div>
    </main>
</template>
