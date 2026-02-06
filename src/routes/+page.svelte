<script lang="ts">
  import { applyAction, enhance } from '$app/forms';
  import LabeledInput from '$components/LabeledInput.svelte';
  import LabeledRadioGroup from '$components/LabeledRadioGroup.svelte';

  const options = [
    { value: '1', label: 'Option 1' },
    { value: '2', label: 'Option 2' },
    { value: '3', label: 'Option 3' },
    { value: '4', label: 'Option 4' }
  ];

  let option = $state('2');
  let submitted = $state('');
</script>

<div class="mx-auto max-w-5xl px-2">
  <h1>Form radio reset demo</h1>
  <p>Change input/radio option, then submit. Without touching radio options, submit again and the hidden input has empty string.</p>

  <form
    method="POST"
    id="myForm"
    class="grid gap-4 bg-muted rounded-lg p-4"
    use:enhance={({ formData }) => {
      return async ({ result, update }) => {
        await applyAction(result);
        submitted = formData.get('option') as string;
        // reset form
        update();
        option = '2';  // resets radio value to '2', but hidden input remains empty
      };
    }}>

    <LabeledInput name="input" label="Input" placeholder="Enter some text, just for demo of form reset" />

    <LabeledRadioGroup
      bind:value={option}
      items={options}
      label="Options"
      name="option" />

    <div>
      <button class="bg-primary text-primary-foreground text-sm font-semibold rounded-md px-4 py-2" type="submit">Submit</button>
    </div>

    <p>Submitted value: {submitted}</p>
  </form>
</div>


