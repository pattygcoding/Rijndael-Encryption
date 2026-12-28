<script setup lang="ts">
import { computed } from "vue";
import type { MenuId } from "../store/session";
import { state, toggleMenu } from "../store/session";

// A custom dropdown rather than a native <select>: the OS draws a select's popup, so
// its height cannot be capped and the option lists would run off the screen.
// `id` doubles as the state key, so the panel knows which value it is showing.
const props = defineProps<{
    id: MenuId;
    options: { value: string; label: string }[];
}>();

const emit = defineEmits<{ pick: [value: string] }>();

const open = computed<boolean>(() => state.openMenu === props.id);

const current = computed<string>(() => state[props.id]);

const currentLabel = computed<string>(() =>
    props.options.find((option) => option.value === current.value)?.label
    ?? props.options[0]?.label
    ?? "",
);

function pick(value: string): void {
    state.openMenu = null;
    emit("pick", value);
}
</script>

<template>
    <div class="relative min-w-0 flex-1">
        <button type="button" aria-haspopup="listbox" :aria-expanded="open" @click.stop="toggleMenu(id)"
                class="flex min-h-11 w-full items-center justify-between gap-2 rounded-md border border-line/10 bg-ink-950 px-2 py-1.5 text-fg-soft transition hover:border-line/20 focus:outline-none focus:border-accent/60 lg:min-h-0 micro">
            <span class="truncate">{{ currentLabel }}</span>
            <svg class="shrink-0 opacity-60" xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M6 9l6 6l6 -6" /></svg>
        </button>
        <div role="listbox" @click.stop
             :class="['absolute left-0 right-0 z-50 mt-1 max-h-56 overflow-y-auto rounded-md border border-line/10 bg-ink-900 py-1 menu-scroll',
                      open ? '' : 'hidden']">
            <button v-for="option in options" :key="option.value" type="button" role="option"
                    :aria-selected="option.value === current"
                    :class="['flex min-h-11 w-full items-center gap-2 px-2.5 py-1.5 text-left transition lg:min-h-0 micro',
                             option.value === current ? 'bg-accent/10 text-accent' : 'text-fg-soft hover:bg-line/5']"
                    @click="pick(option.value)">{{ option.label }}</button>
        </div>
    </div>
</template>
