<script>
	let clicks = $state(0)
</script>

<!-- svelte-ignore a11y_click_events_have_key_events, a11y_no_static_element_interactions -->
<div style="cursor: pointer; font-size: 32px" onclick={() => clicks++}>You clicked {clicks} times</div>
