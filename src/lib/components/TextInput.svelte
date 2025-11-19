<script lang="ts">
    import type { HTMLInputAttributes } from "svelte/elements";

    let {
        placeholder,
        value = $bindable(),
        class: className = "",
        type: inputType,
        ...rest
    }: HTMLInputAttributes = $props();
</script>

<input
    type="text"
    class={[
        "placeholder:text-muted w-full rounded-lg bg-neutral-strong p-3 text-neutral-text transition-colors outline-none disabled:cursor-not-allowed sm:p-3.5",
        className,
    ]}
    {placeholder}
    bind:value
    {...rest}
/>
