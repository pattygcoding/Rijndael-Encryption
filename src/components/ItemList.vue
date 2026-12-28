<script setup lang="ts">
import { computed } from "vue";
import type { LanguageEntry } from "../types";
import { keySizeFor, listMessage, selectLanguage, state, stateUrl, visibleLanguages } from "../store/session";

const groups = computed<{ name: string; items: LanguageEntry[] }[]>(() => {
    if (state.sortMode === "alpha") {
        return [{ name: "", items: [...visibleLanguages.value].sort((a, b) => a.name.localeCompare(b.name)) }];
    }
    const byCategory: Record<string, LanguageEntry[]> = {};
    for (const language of visibleLanguages.value) {
        const name = language.category || "Other";
        (byCategory[name] ??= []).push(language);
    }
    return Object.keys(byCategory)
        .sort((a, b) => a.localeCompare(b))
        .map((name) => ({ name, items: byCategory[name] }));
});

// The list is real links, so every language can be copied, bookmarked or opened in
// a new tab; a plain left click stays in the page.  A row carries the key size that
// is currently selected (when the language ships it), so switching language keeps
// the size you were reading.
function onSelect(event: MouseEvent, id: string): void {
    if (event.button !== 0 || event.metaKey || event.ctrlKey || event.shiftKey || event.altKey) {
        return;
    }
    event.preventDefault();
    selectLanguage(id);
}
</script>

<template>
    <nav class="min-h-0 flex-1 overflow-y-auto px-1.5 pb-3" aria-label="Languages">
        <p v-if="visibleLanguages.length === 0" class="micro px-3 py-2 text-fg-dim">{{ listMessage }}</p>
        <template v-else v-for="group in groups" :key="group.name">
            <div v-if="group.name" class="flex items-baseline justify-between px-2.5 pb-1 pt-3 text-[10px] leading-4 text-fg-dim">
                <span class="font-medium text-fg-muted">{{ group.name }}</span>
                <span class="tabular-nums">{{ group.items.length }}</span>
            </div>
            <a v-for="language in group.items" :key="language.id"
               :href="stateUrl(language.id, keySizeFor(language.id), state.tab)"
               :aria-current="language.id === state.langId ? 'page' : undefined"
               :class="['flex min-h-11 w-full items-center justify-between gap-2 rounded-md px-2.5 py-1.5 text-left text-[13px] font-medium transition lg:min-h-0 focus-visible:outline focus-visible:outline-1 focus-visible:outline-accent',
                        language.id === state.langId
                            ? 'bg-accent/10 text-accent'
                            : 'text-fg-soft hover:bg-line/5 hover:text-fg']"
               @click="onSelect($event, language.id)">
                <span class="truncate">{{ language.name }}</span>
                <span class="flex shrink-0 items-center gap-1">
                    <span v-if="language.keySizes.length === 1"
                          class="micro rounded border border-accent/30 px-1 py-0.5 text-accent/90"
                          :title="language.keySizes[0] + '-bit only'">{{ language.keySizes[0] }}</span>
                    <span class="lang-tag" :title="language.name">{{ language.extension }}</span>
                </span>
            </a>
        </template>
    </nav>
</template>
