# HackaIF 2026

Site do **HackaIF 2026**, o hackathon da **23ª Semana de Ciência e Tecnologia do IFSP campus Jacareí**, de 26 a 30 de outubro de 2026 no qual participei da organização. Feito para estudantes de **todos os cursos** do campus, inclusive quem nunca participou de um hackathon: explica o que é um hackathon, como montar a equipe e quando o tema seria revelado.

🌐 **Site no ar:** https://helenavieiranasc.github.io/HackaIF/

> [!NOTE]
> O site oficial do hackathon, com a parte do tema e o regulamento completo, foi feito pelo nosso professor para que nós não descobríssemos o tema antes da hora: https://hackathon.ifsp.dev/

## 💡 A ideia

A identidade visual mistura uma **prancheta de desenho técnico**, com grade, marcas de registro e cotas, e **fitas de rotuladora** com letras em relevo, nas cores institucionais do IFSP.

Como o tema era segredo até a reunião de abertura, o site tem uma versão de **pré-anúncio**, que é a que está no ar, e uma versão **completa**, preparada para depois do anúncio.

## 🛠️ Funcionalidades

- [x] **Contagem regressiva** até a revelação do tema, no horário de Brasília.
- [x] **Maquete 3D da semana:** cada dia do evento vira um bloco, e os dias com data confirmada aparecem sólidos e etiquetados. A maquete gira com a rolagem e acompanha o mouse.
- [x] **O que é um hackathon:** uma explicação curta e um diagrama de problema → ideia → solução.
- [x] **Quadro da equipe:** mostra as vagas de uma equipe de 3 a 5 integrantes, com cotas de mínimo e máximo como num desenho técnico.
- [x] **Página trancada:** um cadeado em tela cheia, sobre um fundo desfocado, avisando que o restante seria revelado na segunda-feira. Ao segurar o cadeado, a alça é puxada e ele responde que ainda não abre.
- [x] **Rotuladora:** a pessoa digita o nome da equipe, escolhe a cor da fita e "corta" a etiqueta (versão completa).
- [x] **Responsivo:** de celulares de 280px a telas de 2560px, incluindo celular deitado.
- [x] **Acessibilidade:** HTML semântico, navegação por teclado, foco visível e respeito à preferência de movimento reduzido do aparelho.

## 💻 Tecnologias

- **HTML, CSS e JavaScript:** site estático, sem framework
- **Three.js:** maquete 3D da semana, com um desenho em SVG para aparelhos sem suporte a 3D
- **GSAP + ScrollTrigger:** animações de entrada e de rolagem
- **Node.js:** script que monta a versão do site que vai ao ar
- **GitHub Actions + GitHub Pages:** publicação automática a cada push na `main`

A marca usada é a assinatura oficial do IFSP campus Jacareí, aplicada conforme o manual da marca.

## 👥 Equipe

- [Helena Vieira](https://github.com/helenavieiranasc)
- [Maria Clara Pastor](https://github.com/mariaclarapastorsilva)
- [Camila Rocha Ribeiro](https://github.com/camilaribeirox)
