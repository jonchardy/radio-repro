<script lang="ts">
  import { Label, useId, type WithElementRef } from 'bits-ui';
  import type { HTMLInputAttributes, HTMLInputTypeAttribute } from 'svelte/elements';

  type InputType = Exclude<HTMLInputTypeAttribute, 'file'>;
  type Props = WithElementRef<
    Omit<HTMLInputAttributes, 'type'> & {
      type?: InputType;
      label: string;
      description?: any;
    }
  >;

  const id = useId();

  let {
    ref = $bindable(null),
    value = $bindable(),
    type = 'text',
    class: className = '',
    label,
    description,
    ...restProps
  }: Props = $props();
</script>

<div class={['grid w-full gap-1.5', className]}>
  <Label.Root
    for={id}
    class="text-foreground text-sm leading-none font-semibold peer-disabled:cursor-not-allowed peer-disabled:opacity-70">
    {label}
  </Label.Root>
  <input
    bind:this={ref}
    {id}
    class="border-input bg-background ring-offset-background placeholder:text-muted-foreground focus-visible:ring-ring flex h-10 w-full rounded-md border px-3 py-2 text-base focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:outline-none disabled:cursor-not-allowed disabled:opacity-50 md:text-sm"
    {type}
    bind:value
    {...restProps} />
  {#if description}
    <div class="prose text-muted-foreground text-sm">
      {@render description()}
    </div>
  {/if}
</div>
