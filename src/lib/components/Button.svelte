<script lang="ts">
    import { Button as ButtonPrimitive } from "bits-ui";

    let {
        disabled,
        class: className = "",
        children,
        ...rest
    }: ButtonPrimitive.RootProps = $props();
</script>

<ButtonPrimitive.Root
    {...rest}
    class={[
        "inline-block rounded-lg bg-neutral-main px-5 py-2.5 font-medium text-neutral-text transition-all duration-200 hover:bg-neutral-strong active:scale-[0.98] sm:px-6 sm:py-3",
        disabled ? "pointer-events-none cursor-not-allowed opacity-20" : "",
        className,
    ]}
>
    {@render children?.()}
</ButtonPrimitive.Root>
