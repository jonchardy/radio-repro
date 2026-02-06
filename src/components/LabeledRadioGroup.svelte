<script lang="ts">
  import { Label, RadioGroup, useId, type WithoutChildrenOrChild } from 'bits-ui';

  type Item = {
    value: string;
    label: string;
    disabled?: boolean;
  };

  type Props = WithoutChildrenOrChild<RadioGroup.RootProps> & {
    items: Item[];
    label: string;
  };

  const id = useId();

  let {
    value = $bindable(''),
    items,
    label,
    ...restProps
  }: Props = $props();
</script>

<div class={['grid gap-1.5']}>
  <Label.Root
    for={id}
    class="text-foreground text-sm leading-none font-semibold peer-disabled:cursor-not-allowed peer-disabled:opacity-70">
    {label}
  </Label.Root>
  <RadioGroup.Root bind:value {id} class={['grid grid-cols-2 gap-4 w-fit']} {...restProps}>
    {#each items as item}
      {@const iid = useId()}
      <div class="flex h-10 items-center">
        <RadioGroup.Item
          id={iid}
          value={item.value}
          disabled={item.disabled}
          class="border-input text-primary ring-offset-background focus-visible:ring-ring aspect-square size-4 rounded-full border focus:outline-none focus-visible:ring-2 focus-visible:ring-offset-2 disabled:cursor-not-allowed disabled:opacity-50 data-[state=checked]:border-primary data-[state=checked]:border-5" />
        <Label.Root for={iid} class="pl-2">{item.label}</Label.Root>
      </div>
    {/each}
  </RadioGroup.Root>
</div>
