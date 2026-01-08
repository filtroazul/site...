<template>
  <main
    class="mt-10 md:mt-1 flex flex-col-reverse gap-8 items-center md:flex-row md:gap-16 md:justify-center min-h-[65vh] md:min-h-[80vh] w-full">
    <div class="space-y-2 text-center md:text-left px-10">
      <p class="text-transparent bg-clip-text bg-gradient-to-r from-[#5A2D22] to-[#7B3F3F]">Olá! Eu sou</p>
      <h1 class="text-4xl font-bold md:text-5xl text-[#D4CFCB] fadein-up">Marcela Correa</h1>
      <div class="py-2">
        <h1
          class="typewrite text-xl font-semibold text-transparent bg-clip-text bg-gradient-to-r from-[#5A2D22] to-[#7B3F3F] md:text-2xl fadein-up"
          ref="typewriter">
          <span class="wrap">{{ txt }}</span>
        </h1>
      </div>
      <p class="text-[#D4CFCB] pr-4 fade-in-from-left">Bem vindo(a) ao meu site. <span class="wave">👋🏼</span></p>
      <br>
    </div>
    <div class="flex justify-center md:justify-start fadein-right">
      <img alt="avatar" fetchpriority="high" width="300" height="300" decoding="async"
        class="w-10/12 md:h-auto rounded-full border-4 border-[#5A2D22] shadow-soft-marrom pict" src="./Cereja.jpg">
    </div>
  </main>
</template>

<script>
export default {
  name: 'HomeView',
  data() {
    return {
      toRotate: [
        "Publicitária,",
        "Estrategista de Marketing,",
        "Premiada na Expocom Sudeste,",
        "Estrategista de Texto,"
      ],
      period: 2000,
      txt: '',
      loopNum: 0,
      isDeleting: false,
    };
  },
  mounted() {
    this.$nextTick(() => {
      this.tick();
    });
  },
  methods: {
    tick() {
      let typewriter = this.$refs.typewriter;
      if (!typewriter) return;

      let i = this.loopNum % this.toRotate.length;
      let fullTxt = this.toRotate[i];

      this.txt = this.isDeleting
        ? fullTxt.substring(0, this.txt.length - 1)
        : fullTxt.substring(0, this.txt.length + 1);

      typewriter.innerHTML = `<span class="wrap">${this.txt}</span>`;

      let delta = 200 - Math.random() * 100;
      if (this.isDeleting) delta /= 2;

      if (!this.isDeleting && this.txt === fullTxt) {
        delta = this.period;
        this.isDeleting = true;
      } else if (this.isDeleting && this.txt === '') {
        this.isDeleting = false;
        this.loopNum++;
        delta = 500;
      }

      setTimeout(() => this.tick(), delta);
    },
  }
};
</script>

<style>
html, body {
  width: 100%;
  height: 100%;
  margin: 0;
  padding: 0;
  overflow-x: hidden;
  overflow-y: scroll;
  background: linear-gradient(160deg, #2e1b16 10%, #1A0A0A 90%);
  color: #D4CFCB;
  font-family: 'Poppins', sans-serif;
}

.typewrite > .wrap {
  border-right: 0.08em solid #D4CFCB;
}

.wave {
  animation: wave-animation 2.5s infinite;
  transform-origin: 70% 70%;
  display: inline-block;
}

@keyframes wave-animation {
  0% { transform: rotate(0deg); }
  10% { transform: rotate(14deg); }
  20% { transform: rotate(-8deg); }
  30% { transform: rotate(14deg); }
  40% { transform: rotate(-4deg); }
  50% { transform: rotate(10deg); }
  60% { transform: rotate(0deg); }
  100% { transform: rotate(0deg); }
}

/* Brilho sutil no marrom escuro */
.shadow-soft-marrom {
  box-shadow: 0px 0px 40px -5px rgba(90, 45, 34, 0.45); /* mesma vibe do #5A2D22 */
}

.pict {
  -webkit-box-shadow: 0px 0px 40px -5px rgba(90, 45, 34, 0.45);
  -moz-box-shadow: 0px 0px 40px -5px rgba(90, 45, 34, 0.45);
  transition: transform 0.3s ease;
}

.fadein-up {
  opacity: 0;
  animation: fadeInUp 0.5s forwards;
  animation-delay: 500ms;
}

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(100%);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.fade-in-from-left {
  opacity: 0;
  animation: fadeInLeft 0.5s ease-out forwards;
  animation-delay: 500ms;
}

@keyframes fadeInLeft {
  0% { opacity: 0; transform: translateX(-100%); }
  100% { opacity: 1; transform: translateX(0); }
}

.fadein-right {
  opacity: 0;
  animation: fadeInRight 0.5s ease-out forwards;
  animation-delay: 500ms;
}

@keyframes fadeInRight {
  0% { opacity: 0; transform: translateX(100%); }
  100% { opacity: 1; transform: translateX(0); }
}
</style>
