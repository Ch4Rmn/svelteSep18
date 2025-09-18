<script>
	import Header from './header.svelte';

	let num1 = 1;
	let num2 = 2;

	$: total = num1 + num2;

	let count = 0;
	let double;

	$: double = count * 2;
</script>

<Header />
<h1>{total}</h1>

<button on:click={() => (num1 += 1)}>Num1</button>
<button on:click={() => (num2 += 1)}>Num2</button>
<h1>Welcome to SvelteKit</h1>
<p>Visit <a href="https://svelte.dev/docs/kit">svelte.dev/docs/kit</a> to read the documentation</p>

<h1>{double}</h1>
<button on:click={() => (count += 1)}>Num1</button>
