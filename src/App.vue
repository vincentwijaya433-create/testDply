<template>
  <div class="game">
    <h1>Test game tap tap</h1>
    <p>Score: {{ score }}</p>
    <div class="play-area" @click="missedTap">
      <div
        v-for="(heart, index) in hearts"
        :key="index"
        class="heart"
        :style="{ top: heart.y + 'px', left: heart.x + 'px' }"
        @click.stop="hitHeart(index)"
      >
        🍉
      </div>
    </div>
  </div>
</template>

<script>
import Swal from "sweetalert2";

export default {
  data() {
    return {
      score: 0,
      hearts: [],
      gameInterval: null,
    };
  },
  methods: {
    spawnHeart() {
      const x = Math.random() * (window.innerWidth - 50);
      const y = Math.random() * (window.innerHeight - 200);
      this.hearts.push({ x, y });

      setTimeout(() => {
        this.hearts.shift();
      }, 6000);
    },
    hitHeart(index) {
      this.score++;
      this.hearts.splice(index, 1);

      if (this.score >= 5) {
        Swal.fire({
          title: "YUK JADIAN 🎉🎉",
          html: `
            <button id="yesBtn" class="swal2-confirm swal2-styled">Mauuu! 😍</button>
            <button id="noBtn" class="swal2-cancel swal2-styled">Tidak 😢</button>
          `,
          showConfirmButton: false, // kita pakai custom button
          didOpen: () => {
            const yesBtn = document.getElementById("yesBtn");
            const noBtn = document.getElementById("noBtn");

            yesBtn.addEventListener("click", () => {
              Swal.fire("Yey yey, kontrak darah YAAA ❤️");
            });

            noBtn.addEventListener("mouseover", () => {
              // kalau diarahkan ke tombol Tidak → pindah posisi random
              const x = Math.random() * 200 - 100;
              const y = Math.random() * 200 - 100;
              noBtn.style.transform = `translate(${x}px, ${y}px)`;
              noBtn.style.transition = "transform 0.2s";
            });
          },
        });
      }
    },

    missedTap() {
      // opsional: kalau klik kosong bisa kurangi skor
      this.score = Math.max(0, this.score - 1);
    },
  },
  mounted() {
    // jalankan spawn tiap 1 detik
    this.gameInterval = setInterval(this.spawnHeart, 1000);
  },
  beforeUnmount() {
    clearInterval(this.gameInterval);
  },
};
</script>

<style>
.game {
  text-align: center;
  font-family: sans-serif;
}
.play-area {
  position: relative;
  width: 100%;
  height: 80vh;
  background: #fce4ec;
  overflow: hidden;
}
.heart {
  position: absolute;
  font-size: 2rem;
  cursor: pointer;
  user-select: none;
}
</style>
