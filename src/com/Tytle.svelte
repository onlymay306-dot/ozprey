<script>
	import { gsap } from "gsap";
	import { onMount } from "svelte";

	onMount(() => {
		gsap.fromTo(
			".hp",
			{ x: 0, y: "100%", opacity: 0 },
			{
				x: 0,
				y: 0,
				opacity: 1,
				stagger: 0.8,
				ease: "power2",
				duration: 1,
				delay: 1,
			},
		);
	});
</script>

<div class="hpc"><span class="hp">About </span></div>

<style>
	.hpc {
		height: 100px;
		text-align: center;

		background-color: gold;
	}
	.hp {
		display: inline-block;
		margin-top: 30px;

		font-family: var(--textf);
		font-size: xx-large;

		background-color: var(--bg);
		color: var(--fill);
	}
</style>
