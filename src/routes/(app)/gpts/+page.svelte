<script lang="ts">
	import { goto } from '$app/navigation';
import { user } from '$lib/stores';
import { onMount } from 'svelte';

	onMount(() => {
		const unsubscribe = user.subscribe((sessionUser) => {
			if (sessionUser === undefined) {
				return;
			}

			if (sessionUser?.role !== 'admin') {
				if (sessionUser?.permissions?.workspace?.models) {
					goto('/gpts/models');
				} else if (sessionUser?.permissions?.workspace?.knowledge) {
					goto('/gpts/knowledge');
				} else {
					goto('/');
				}
			} else {
				goto('/gpts/models');
			}
		});

		return () => {
			unsubscribe();
		};
	});
</script>
