<script>
  import { swan } from "../te/var";
  import { loader } from "../te/loader.js";
  import { gsap } from "gsap";
  import { onMount } from "svelte";

  // onMount(loader);

  onMount(() => {
    gsap.to(".lp", { delay: 5, height: 0 });
    gsap.to(".boi", { delay: 5, width: 0 });
    gsap.to("#logo", { delay: 4, opacity: 0 });
  });
</script>

<div class="lp">
  <div class="boi">
    <svg viewBox="0 0 40 40">
      <g transform="translate(5 5)">
        <path id="logo" d={swan} />
      </g>
    </svg>
  </div>
  <!-- <div class="counter">0</div> -->
</div>

<style>
  .lp {
    position: fixed;
    width: 100%;
    height: 100%;
    z-index: 10000;

    display: flex;
    justify-content: center;
    align-items: center;

    background-color: var(--bg);
  }
  .boi {

    aspect-ratio: 1/1;
    width: 15vmin;
  }

  #logo {
    stroke-width: 1;
    stroke-linecap: "round";
    stroke-linejoin: "round";
    stroke-dasharray: 130;
    stroke-dashoffset: 160;
    fill: var(--fill);
    animation: dashy 4s cubic-bezier(0.01, 0.69, 0.97, 1) 0s 1;
  }
  @keyframes dashy {
    0% {
      stroke-dashoffset: 130;
      fill: transparent;
      stroke: var(--fill);
    }
    5% {
      stroke-dashoffset: 130;
      fill: transparent;
      stroke: var(--fill);
    }

    80% {
      fill: transparent;
      stroke: var(--fill);
    }
    99% {
      stroke-dashoffset: 0;
      fill: var(--fill);
      stroke-width: 0.5;
      stroke: var(--fill);
    }
    100% {
      stroke-dashoffset: 0;
      fill: var(--fill);
      stroke-width: 0;
    }
  }
</style>
