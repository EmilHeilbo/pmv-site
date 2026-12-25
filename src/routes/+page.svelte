<script>
	import { getContext } from 'svelte';
	const m = getContext('paraglide-messages');
</script>

<p>{m['home.disclaimer']()}</p>
