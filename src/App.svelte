<script>
import { gsap } from "gsap";
	import { caty } from "./te/var";
	import { navigate, page } from "./te/store";
	// PAGES

  import Kl from "./com/Mehnu.svelte";
  import Tytle from "./com/Tytle.svelte";
  import Mdma from "./com/Loading.svelte";
    import Dataviz from "./com/Dataviz.svelte";

		const wmm = 500;
	$: status = false;
	const hio = () => {
		status = !status;
		if (status == true) {
			gsap.fromTo(
				".pagename",
				{ color: "navy" },
				{
					delay: 1.5,
					backgroundColor: "transparent",
					color: "ghostwhite",
					ease: "ease.in",
				},
			);
		} else {
			gsap.to(".pagename", {
				delay: 0.1,
				backgroundColor: "transparent",
				color: "transparent",
			});
		}
	};
</script>




    <!-- <Mdma /> -->
    <div class="jake">
  
      <button class="catmenu" on:click={hio} on:click={() => navigate("home")} >
        <svg viewBox="0 0 30 30">
          <g transform="translate(0 3)">
            <path id="caty" d={caty[1]} />
          </g>
        </svg>
      </button>
  
      <div class={status ? "mopen" : "mclose"}>
            <Kl>
              <button
              slot="home"
              class="pagebutton"
              on:click={() => navigate("home")}
              on:click={hio}>Home
            </button>
            <button
            slot="about"
            class="pagebutton"
            on:click={() => navigate("about")}
            on:click={hio}>About
          </button>
        <button
            slot="dataviz"
            class="pagebutton"
            on:click={() => navigate("dataviz")}
            on:click={hio}>Dataviz</button>
          <button
            slot="glossary"
            class="pagebutton"
            on:click={() => navigate("glossary")}
            on:click={hio}>Glossary</button>
          <button slot="close" class="pagebutton" on:click={hio}
            >Close</button>
            </Kl>   
      </div>

      <main>
        {#if $page === "home"}
  <Tytle />

        {:else if $page === "about"}
		<Tytle />
        {:else if $page === "glossary"}
		<Tytle />
        {:else if $page === "dataviz"}
		<Dataviz />
        {/if}
      </main>
 

       
      <!-- <svelte:component this={rv} /> -->
    </div>
  
    <div class="desktop"><div>View in Desktop</div></div>




<style>
	/* #help{fill: purple;
	background-color: aqua;
width: 500px;height: 500px;} */
	@media (min-aspect-ratio: 3/1) {
		.jake {
			display: none;
		}
		.desktop {
			display: block;
		}
	}
	@media (max-aspect-ratio: 1/3) {
		.jake {
			display: none;
		}
		.desktop {
			display: block;
		}
	}
	@media (min-aspect-ratio: 1/3) {
		.desktop,
		.desktop div {
			display: none;
		}
	}
	/* @media (max-width:500px) {
	  .jake{      display: none;    }
	  .desktop div {      display: block;    }
	}  */
	@font-face {
		font-family: "Broco";
		src: url("./datas/BricolageGrotesque_24pt-Medium.ttf");
	}
	@font-face {
		font-family: "Baskerville Light-Italic";
		font-style: normal;
		font-weight: normal;
		src:
			local("Baskerville Light-Italic"),
			url("./datas/font/BaskervilleItalicBT.woff") format("woff");
	}

	:root {
		--bg: ghostwhite;
		--fill: navy;
		--textf:"Baskerville Light-Italic";


		/* background-color: rgb(247, 220, 171);
		color: rgb(39, 0, 0); */
	}

	/* body {
		width: 100%;
		height: 100%;
		background-color: var(--filler);
		background-color: magenta;
		filter: grayscale(25%);
	} */

	/* Menu Button */

	.catmenu {
		position: absolute;
		right: clamp(10px, 5vmin, 15px);
		top: clamp(10px, 5vmin, 15px);
		z-index: 11;
		width: clamp(50px, 10vmin, 120px);
		aspect-ratio: 1/1;
		cursor: pointer;
        border-style: none;
		background-color: transparent;
		/* color: purple; */
		mix-blend-mode: darken;
		

	}
	.catmenu > svg {
		/* fill: var(--fill); */
		fill: var(--fill);
	}

	/* Menu Panel */

	.mopen,
	.mclose {
		position: absolute;
		left: 0;
		top: 0;
		z-index: 10;
		display: flex;
		transform-origin: 50% 50%;
		transition: height 1s ease-in-out;
		mix-blend-mode: darken;
	}
	.mopen {
		height: 60vmin;
	}
	.mclose {
		height: 0;
	}

	/* Each Menu Icons */

	.pagebutton {
		display: inline-block;
		font-family: "Baskerville Light-Italic";
		font-size: clamp(20px, 2em, 25px);
		background-color: transparent;
		color: var(--filler);
		cursor: pointer;
		border: 0px solid;
		/* transition: opacity 5s ease-in-out 10s ; */
	}
	@media (orientation: portrait) {
		.mopen {
			height: 90vh;
		}
	}

	.desktop {
		background-color: var(--fill);
		display: flex;
		justify-content: center;
		align-items: center;
	}
</style>
