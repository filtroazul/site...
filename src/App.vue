<template>
  <div class="app-layout">
    <!-- NAVBAR FIXA -->
    <nav class="max-w-7xl px-5 md:fixed top-0 z-[98] w-screen backdrop-blur-md bg-transparent bg-opacity-0">
      <div class="container mx-auto flex flex-wrap items-center justify-between py-4">
        <!-- LOGO/PORTFÓLIO -->
        <button @click="redirectToHome" class="flex">
          <span class="self-center text-lg text-[#5A2D22] font-semibold whitespace-nowrap fadein-bot hover:text-[#D4A373]">Portfólio</span>
        </button>

        <!-- LINKS CENTRAIS -->
        <div class="hidden md:flex justify-center items-center w-full md:w-auto md:order-1">
          <ul class="flex space-x-8 mt-0 text-sm font-medium">
            <li>
              <router-link to="/" class="fadein-bot text-[#D4CFCB] hover:text-[#5A2D22] md:p-0">
                Início
              </router-link>
            </li>
            <li>
              <router-link to="/about" class="fadein-bot fadein-1 text-[#D4CFCB] hover:text-[#5A2D22] md:p-0">
                Sobre mim
              </router-link>
            </li>
            <li>
              <router-link to="/portfolio" class="fadein-bot fadein-2 text-[#D4CFCB] hover:text-[#5A2D22] md:p-0">
                Portfólio
              </router-link>
            </li>
          </ul>
        </div>
      </div>
    </nav>

    <!-- CONTEÚDO -->
    <div class="md:mt-[100px]">
      <router-view />
    </div>

    <!-- FOOTER MOBILE -->
    <footer class="block md:hidden fixed bottom-0 left-0 right-0 rounded-t-3xl border border-[#2D1A1A] bg-transparent bg-opacity-0 backdrop-blur-md">
      <nav class="flex justify-around py-4 text-xs">
        <router-link to="/" class="text-[#D4CFCB] hover:text-[#5A2D22]">Início</router-link>
        <router-link to="/about" class="text-[#D4CFCB] hover:text-[#5A2D22]">Sobre Mim</router-link>
        <router-link to="/portfolio" class="text-[#D4CFCB] hover:text-[#5A2D22]">Portfólio</router-link>
      </nav>
    </footer>
  </div>
</template>

<script>
export default {
  methods: {
    redirectToHome() {
      this.$router.push('/')
    }
  }
}
</script>

<style>
/* Layout geral com fundo marrom + imagem ondas */
.app-layout {
  min-height: 100vh;
  background: linear-gradient(160deg, rgba(46, 27, 22, 0.92) 10%, rgba(26, 10, 10, 0.95) 90%),
              url('./ondas.png') no-repeat center center fixed;
  background-size: cover;
  background-attachment: fixed;
  background-blend-mode: multiply;
  color: #D4CFCB;
  font-family: 'Poppins', sans-serif;
}

/* Scrollbar customizada */
::-webkit-scrollbar {
  width: 5px;
  height: 5px;
}
::-webkit-scrollbar-track {
  background: #120808;
  border-radius: 5px;
}
::-webkit-scrollbar-thumb {
  background: #5A2D22;
  border-radius: 5px;
}
::-webkit-scrollbar-button {
  width: 20px;
}

/* Base */
body {
  font-family: 'Poppins', sans-serif;
  background: transparent !important;
  color: #D4CFCB;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  overflow-x: hidden;
}

*,
*::before,
*::after {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

/* Navegação */
nav a {
  font-weight: bold;
  color: #D4CFCB;
  transition: color 0.3s;
}
nav a.router-link-exact-active {
  display: inline-flex;
  flex-direction: column;
  color: #5A2D22;
}
nav a.router-link-exact-active::after {
  content: "";
  margin-top: 0.08em;
  width: 100%;
  height: 4px;
  border-radius: 2px;
  background-color: #5A2D22;
}
nav a.router-link-exact-active:hover {
  color: #5A2D22;
}

/* Animação */
@keyframes fadeInLeft {
  0% { opacity: 0; transform: translateX(-100%); }
  100% { opacity: 1; transform: translateX(0); }
}
</style>
