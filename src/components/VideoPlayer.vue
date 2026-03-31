<template>
  <div class="video-container">
    <h2>Ele gosta de caminhar</h2>

    <div class="video-wrapper">
      <iframe
        src="https://www.youtube.com/embed/6wa_dlmTFpY?autoplay=1&mute=1&loop=1&playlist=6wa_dlmTFpY"
        title="Furret gosta de caminhar"
        loading="lazy"
        allow="autoplay; encrypted-media, picture-in-picture"
        allowfullscreen
      >
      </iframe>

    </div>
    <h2>Furret é um pokemon que gosta de caminhar</h2>
  </div>
</template>

<style>
.video-container {
  width: 90%;
  max-width: 800px;
  margin: auto;
  text-align: center;
}


.video-wrapper {
  width: 100%;
  aspect-ratio: 16 / 9;
  border-radius: 15px;
  overflow: hidden;
  transition: transform 0.3s;
}

/* Hover */
.video-wrapper:hover {
  transform: scale(1.01);
}


.video-wrapper iframe {
  width: 100%;
  height: 100%;
  border: none;
}
</style>
