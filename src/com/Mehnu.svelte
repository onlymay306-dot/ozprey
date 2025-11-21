<div class="boxes">

  <div id="b1">
    <slot name="home"></slot>
    <slot name="about"></slot>
    <slot name="dataviz"></slot>
    <slot name="glossary"></slot>
    <slot name="close"></slot>
  </div>

  <div id="b2">
    <i>Carpe diem</i>
  </div>

</div>

<style>
  .boxes {

    border-radius: 2rem;
    border-top-left-radius: 0em;
    border-top-right-radius: 0em;

    overflow-x: auto;
    scroll-snap-type: x mandatory;
    scroll-behavior: smooth;
    -webkit-overflow-scrolling: touch;
  }

  .boxes::-webkit-scrollbar {
    width: 15px;
    height: 15px;
  }
  .boxes::-webkit-scrollbar-track {
    background: transparent;
  }

  .boxes::-webkit-scrollbar-thumb {
    background: var(--filler);
    /* border-radius: 10px; */
  }
  #b1,
  #b2 {

    background-color: var(--fill);
    mix-blend-mode: difference;
    box-shadow: 10px 5px 5px red;
  }
  /* @media (orientation: portrait) {
    #b2 {
      justify-content: space-evenly;
      flex-direction: column;
    }
  } */
</style>
