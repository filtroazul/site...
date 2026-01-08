<script>
export default {
  data() {
    return {};
  }
}
</script>

<template>
  <div
    class="bg-[#1e1e1f] px-5 py-5 md:px-12 md:py-10 text-left border border-[#383838] rounded-3xl text-amber-50 mx-3 mb-5">
    <article data-page="about">
      <header>
        <div class="text-2xl font-bold text-white mb-5 fadein-bot title-section flex items-center">
          Sobre mim &nbsp;
          <div class="h-[1px] w-32 bg-dark-wine md:w-96 aos-init aos-animate" data-aos="zoom-in-left"
            data-aos-duration="600"></div>
        </div>
      </header>

      <section
        class="text-sm md:text-lg text-justify flex flex-col items-center gap-4 md:flex-row md:gap-8 md:justify-center">
        <div class="flex justify-center">
          <img class="w-9/12 rounded-full mb-3 fadein-up" src="./fotin.png" alt="Foto">
        </div>
        <div class="md:w-7/12 text-center md:text-justify">
          <p class="mb-3 md:mb-7 fadein-left fadeins-1">
            &nbsp; &nbsp; &nbsp; Olá, eu sou Marcela Correa! Publicitária em formação pela FAESA (atualmente me formo agora no segundo semestre de 2026) e atuo como estrategista de texto e marketing. Apaixonada por transformar ideias em narrativas que conectam, fui premiada na categoria spot em grupo na Expocom Sudeste, e sigo desenvolvendo projetos que misturam criatividade, propósito e comunicação eficaz. Tenho sede pelo aprendizado. Nós nunca sabemos o suficiente, pois a busca nunca acaba enquanto estamos vivos.
          </p>
        </div>
      </section>
    </article>
  </div>

  <div class="px-5 py-5 md:px-12 md:py-10 text-left text-white mx-3">
    <article data-page="about">
      <header>
        <div class="text-2xl font-bold text-white mb-5 fadein-bot title-section flex items-center">
          <div class="h-[1px] w-10 bg-dark-wine md:w-20 aos-init aos-animate" data-aos="zoom-in-left" data-aos-duration="600"></div>
          &nbsp; Habilidades
        </div>
      </header>
      <section>
        <ul class="list-disc pl-6 space-y-2 text-base leading-relaxed md:text-lg text-white">
          <li>Redação publicitária e storytelling</li>
          <li>Criação de roteiros para spot, vídeo e branded content</li>
          <li>Planejamento de campanhas e conteúdo estratégico</li>
          <li>Domínio em pacote Adobe (Illustrator, Photoshop)</li>
          <li>Gestão de redes sociais</li>
          <li>Pesquisa e análise de público-alvo</li>
          <li>Criação de identidade verbal para marcas</li>
          <li>Organização, proatividade e comunicação interpessoal</li>
        </ul>
      </section>

      <!-- EXPERIÊNCIAS -->
      <header class="mt-10">
        <div class="text-2xl font-bold text-white mb-5 fadein-bot title-section flex items-center">
          <div class="h-[1px] w-10 bg-dark-wine md:w-20 aos-init aos-animate" data-aos="zoom-in-left" data-aos-duration="600"></div>
          &nbsp; Experiências
        </div>
      </header>
      <section class="space-y-6 text-base leading-relaxed md:text-lg text-white">
        <div>
          <p class="font-bold">Estágio: Agência Projetar</p>
          <p class="italic mb-1">abril de 2024</p>
          <p>Atendimento publicitário, coordenação da equipe, elaboração de planejamentos estratégicos, alinhamento de briefing com cliente, programação de conteúdos, elaboração de roteiros de vídeo.</p>
        </div>

        <div>
          <p class="font-bold">Estágio: Agência Preview</p>
          <p class="italic mb-1">janeiro de 2023</p>
          <p>Estágio em agência na área de atendimento, acompanhamento do andamento de demandas com a equipe, reunião com clientes, criação do planejamento mensal para o cliente, organização das demandas no calendário, postagens de conteúdos na meta.</p>
        </div>

        <div>
          <p class="font-bold">Estágio: Clínica Vanessa Cabral</p>
          <p class="italic mb-1">dezembro de 2022</p>
          <p>Estágio em clínica de estética, onde fazia gravação e edição de conteúdos relacionados, acompanhava tendências, estudo de tendências mercadológicas deste nicho.</p>
        </div>

        <div>
          <p class="font-bold">Estágio: Clínica Ingrid Telles</p>
          <p class="italic mb-1">setembro de 2022</p>
          <p>Estágio em clínica dermatológica na função de Social Mídia. Pesquisa de imagens sobre tendências digitais, criação de vídeos, criação de artes para postagens, postagens na Meta, planejamento da semana.</p>
        </div>

        <div>
          <p class="font-bold">Estágio: Borogodó moda consciente</p>
          <p class="italic mb-1">agosto de 2022</p>
          <p>Estágio em loja de roupas na função de Social Mídia. Criação de conteúdo, planejamento, atendimento, pesquisa de audiência, produção de conteúdo, edição de fotos e vídeos.</p>
        </div>
      </section>
    </article>
  </div>
</template>

<style>
.fadein-left {
  opacity: 0;
  animation: fadeInLeft 0.5s ease-out forwards;
}

@keyframes fadeInLeft {
  0% {
    opacity: 0;
    transform: translateX(100%);
  }

  100% {
    opacity: 1;
    transform: translateX(0);
  }
}

.fadeins-1 {
  animation-delay: 500ms;
}

.fadeins-2 {
  animation-delay: 800ms;
}
</style>
