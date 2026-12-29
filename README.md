
<h1 align="center">📖 Ver-se em Versos</h1>

<h3 align="center">Histórias sem ponto final.</h3>

<p align="center">
  Uma experiência digital sobre literatura, amizade, memória e pertencimento.
</p>

<p align="center">
  <img src="screenshots/01-capa.png" alt="Capa do Ver-se em Versos" width="850">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Google%20Apps%20Script-4285F4?style=flat-square&logo=google">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3">
  <img src="https://img.shields.io/badge/Google%20Sheets-34A853?style=flat-square&logo=googlesheets&logoColor=white">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Projeto-2026-344b40?style=flat-square">
  <img src="https://img.shields.io/badge/Versão-2.5.5-870c23?style=flat-square">
  <img src="https://img.shields.io/badge/Status-Em%20utilização-344b40?style=flat-square">
  <img src="https://img.shields.io/badge/Portfólio-Case%20de%20produto-76543b?style=flat-square">
</p>

---

## Sobre o projeto

**Ver-se em Versos** é uma aplicação web de amigo oculto literário que integra tecnologia, storytelling, gamificação, design emocional e memória afetiva.

O projeto nasceu de uma tradição entre amigos que, mesmo vivendo em diferentes regiões do Brasil, encontraram na literatura uma maneira de permanecer conectados.

Mais do que organizar uma troca de presentes, a aplicação propõe uma experiência digital imersiva, construída a partir de uma história compartilhada.

Este repositório apresenta o projeto como um case de desenvolvimento de produto digital, documentando sua origem, concepção, funcionalidades, arquitetura, identidade visual e percepção dos usuários.

## Sumário

- [A origem](#a-origem)
- [O desafio](#o-desafio)
- [A jornada dos participantes](#a-jornada-dos-participantes)
- [A solução](#a-solução)
- [Funcionalidades](#funcionalidades)
- [Galeria da aplicação](#galeria-da-aplicação)
- [Design e experiência do usuário](#design-e-experiência-do-usuário)
- [Identidade visual](#identidade-visual)
- [Percepção dos usuários](#percepção-dos-usuários)
- [Tecnologias utilizadas](#tecnologias-utilizadas)
- [Arquitetura](#arquitetura)
- [Decisões de desenvolvimento](#decisões-de-desenvolvimento)
- [Competências exploradas](#competências-exploradas)
- [Aprendizados](#aprendizados)
- [Privacidade e código-fonte](#privacidade-e-código-fonte)
- [Autor](#autor)

---

## A origem

Durante três anos, entre 2013 e 2015, estudamos e vivemos juntos na Escola Sesc de Ensino Médio, uma instituição com regime de internato que reuniu estudantes de diferentes regiões do Brasil.

Compartilhamos descobertas, desafios, experiências e histórias que marcaram profundamente nossas vidas.

Após a conclusão do ensino médio, muitos retornaram aos seus estados de origem. A distância geográfica passou a fazer parte da nossa realidade, mas a amizade permaneceu.

Como forma de preservar esses vínculos, criamos uma tradição anual: nosso amigo oculto de livros.

A cada edição, realizamos um sorteio, compartilhamos nossos desejos literários, compramos livros e os enviamos para diferentes lugares do país.

Somente quando todos recebem seus presentes, nos reunimos virtualmente para a grande revelação.

Em 2026, decidi transformar essa tradição em uma experiência digital ainda mais imersiva, personalizada e conectada à nossa história.

Assim nasceu o **Ver-se em Versos**.

## O desafio

> Como utilizar a tecnologia para fortalecer vínculos afetivos entre pessoas que compartilham uma história, mas vivem geograficamente distantes?

O desafio não consistia apenas em organizar informações ou automatizar processos.

Era necessário construir uma experiência capaz de despertar sentimentos de nostalgia, conforto, reconhecimento e pertencimento.

A proposta foi utilizar a tecnologia como instrumento de aproximação humana, respeitando a identidade e as particularidades de uma comunidade já existente.

## A jornada dos participantes

A tradição envolve diferentes etapas, desde a organização do sorteio até o encontro virtual de encerramento.

```mermaid
flowchart TD
    A[Organização do amigo oculto] --> B[Sorteio dos participantes]
    B --> C[Compartilhamento dos desejos literários]
    C --> D[Consulta aos desejos e dados do presenteado]
    D --> E[Compra e envio dos livros]
    E --> F[Recebimento dos presentes]
    F --> G{Todos receberam?}
    G -->|Não| H[Aguardar os demais participantes]
    H --> F
    G -->|Sim| I[Encontro virtual]
    I --> J[Revelação coletiva]
```

O aplicativo atua como uma camada de interação e organização ao longo dessa jornada, incorporando experiências narrativas, correspondências e elementos de gamificação.

A compra, o envio e o recebimento dos livros acontecem fora da aplicação, mantendo a dimensão física e afetiva da tradição.

## A solução

A aplicação foi concebida a partir da metáfora de um livro interativo, no qual cada participante percorre diferentes capítulos de uma história coletiva.

A experiência combina:

- Identidade visual inspirada em livros e memórias.
- Navegação por capítulos e marcadores de páginas.
- Elementos de gamificação.
- Trilha sonora integrada.
- Retratos personalizados em pixel art.
- Correspondências anônimas.
- Referências à trajetória compartilhada pelos participantes.
- Uma jornada que culmina na revelação coletiva.

Cada elemento foi pensado para aproximar emocionalmente os participantes, mesmo diante da distância física.

---

## Funcionalidades

| Funcionalidade | Descrição |
| --- | --- |
| Acesso individual | Ambiente personalizado para cada participante. |
| Prólogo | Introdução narrativa à experiência e à história do grupo. |
| Meu sorteio | Registro do resultado do sorteio realizado pelo grupo e consulta das informações do presenteado. |
| Biblioteca de desejos | Consulta aos livros desejados pelos participantes. |
| Galeria de personagens | Retratos ilustrados e títulos literários personalizados. |
| Correspondências | Envio e recebimento de mensagens anônimas. |
| Meus palpites | Dinâmica de adivinhação sobre os amigos ocultos. |
| Revelação | Descoberta coletiva dos resultados e conferência dos palpites. |
| Trilha sonora | Ambientação musical integrada à experiência. |
| Painel administrativo | Monitoramento dos registros e gerenciamento da revelação. |
| Interface responsiva | Adaptação a computadores e dispositivos móveis. |

---

## Galeria da aplicação

A identidade visual do Ver-se em Versos foi concebida a partir da metáfora de um livro interativo, combinando elementos literários, referências afetivas e uma estética nostálgica.

### 01. Capa e acesso

A primeira interação simula a abertura de um livro.

Em vez de uma tela convencional de login, o participante encontra uma capa personalizada que introduz a narrativa e a identidade visual da aplicação.

<p align="center">
  <img src="screenshots/01-capa.png" alt="Capa e tela de acesso" width="850">
</p>

### 02. Prólogo — Nossa história

A jornada começa com uma narrativa sobre a trajetória compartilhada pelos participantes, estabelecendo uma conexão emocional com a experiência.

A interface reproduz as páginas de um livro, com marcadores laterais, capítulos e indicadores de progresso.

<p align="center">
  <img src="screenshots/02-prologo.png" alt="Prólogo do aplicativo" width="850">
</p>

### 03. Biblioteca de desejos

Um álbum interativo de retratos reúne os participantes e permite explorar seus desejos literários.

A biblioteca transforma uma lista convencional de presentes em uma experiência de descoberta.

<p align="center">
  <img src="screenshots/03-biblioteca.png" alt="Biblioteca de desejos" width="850">
</p>

### 04. Personagens e personalização

Cada participante possui um retrato ilustrado, um título literário personalizado e sua própria lista de desejos.

A proposta é reconhecer a individualidade de cada pessoa dentro da narrativa coletiva.

<p align="center">
  <img src="screenshots/04-personagem.png" alt="Perfil literário personalizado" width="750">
</p>

### 05. Correspondências secretas

Um espaço de interação anônima inspirado em cartas manuscritas, resgatando a dimensão afetiva da comunicação.

Os participantes podem enviar, receber e responder mensagens sem revelar sua identidade na interface.

<p align="center">
  <img src="screenshots/05-correspondencias.png" alt="Correspondências secretas" width="450">
</p>

---

## Design e experiência do usuário

O desenvolvimento foi orientado por cinco dimensões principais.

### Design emocional

Utilização de elementos visuais, sonoros e narrativos para despertar emoções e memórias afetivas.

### Storytelling

Organização da experiência em capítulos, transformando a navegação em uma jornada narrativa.

### Gamificação

Incorporação de elementos lúdicos, palpites, personagens, progressão e descobertas para estimular a participação.

### Pertencimento

Personalização da experiência a partir da identidade, das referências e da história compartilhada pelo grupo.

### Experiência multissensorial

Integração entre elementos visuais, textuais e sonoros para construir uma atmosfera de acolhimento e nostalgia.

## Identidade visual

A linguagem visual foi inspirada na materialidade dos livros, nos álbuns de retratos e nas correspondências manuscritas.

### Paleta cromática

| Cor | Código | Aplicação |
| --- | --- | --- |
| Verde floresta | `#344B40` | Ambientação e fundo |
| Vermelho carmim | `#B8142D` | Capa e elementos de destaque |
| Bordô | `#870C23` | Profundidade e acabamento |
| Papel envelhecido | `#F7EFDC` | Páginas e superfícies |
| Marrom | `#76543B` | Molduras e detalhes |

### Tipografia

- **Libre Baskerville:** narrativa e leitura.
- **Caveat:** escrita manuscrita e correspondências.
- **Press Start 2P:** referências à estética dos jogos retrô.

### Elementos de interface

- Capa de livro interativa.
- Páginas com aparência de papel.
- Marcadores laterais coloridos.
- Indicadores de progresso.
- Retratos ilustrados.
- Molduras e sombras.
- Cartas com aparência manuscrita.
- Transições e animações.
- Controles de ambientação sonora.

A composição visual busca estabelecer uma relação entre o universo literário, a nostalgia e a ludicidade.

---

## Percepção dos usuários

### Primeiros acessos

Os primeiros acessos ao aplicativo foram acompanhados por manifestações espontâneas de emoção, nostalgia e identificação com a experiência.

Alguns participantes relataram reações emocionais antes mesmo de explorar todas as funcionalidades.

A música, os elementos narrativos e os detalhes personalizados foram aspectos reconhecidos nos primeiros relatos.

### Dimensões de valor percebido

| Dimensão | Percepção observada |
| --- | --- |
| Impacto emocional | Manifestações espontâneas de emoção durante o primeiro acesso. |
| Ambientação sonora | Reconhecimento da música como elemento de conexão afetiva. |
| Imersão narrativa | Sensação de participar de uma história, e não apenas de utilizar um sistema. |
| Nostalgia | Reconexão com lembranças e experiências do período escolar. |
| Pertencimento | Reconhecimento da história coletiva nos detalhes da aplicação. |
| Valor simbólico | Percepção do aplicativo como uma forma de preservar memórias compartilhadas. |

### Validação qualitativa

Os feedbacks iniciais sugerem que a aplicação foi percebida não apenas como uma ferramenta de organização do amigo oculto, mas também como uma forma de preservar memórias coletivas.

A primeira resposta de alguns usuários não esteve relacionada à eficiência do sistema ou às suas funcionalidades, mas aos sentimentos despertados pela experiência.

Essa percepção constitui uma evidência qualitativa relevante em relação à proposta original do projeto.

Os relatos foram coletados espontaneamente durante os primeiros acessos e não representam uma pesquisa quantitativa de satisfação, uma avaliação formal de usabilidade ou uma mensuração de impacto.

---

## Tecnologias utilizadas

| Tecnologia | Aplicação |
| --- | --- |
| Google Apps Script | Back-end, processamento e regras de negócio. |
| JavaScript | Interatividade e gerenciamento da interface. |
| HTML5 | Estrutura da aplicação. |
| CSS3 | Identidade visual, animações e responsividade. |
| Google Sheets | Armazenamento e organização dos dados. |
| Google Drive | Armazenamento de recursos multimídia. |
| Properties Service | Gerenciamento de propriedades e sessões. |
| Lock Service | Controle de operações concorrentes. |
| Google Fonts | Composição tipográfica. |

## Arquitetura

```mermaid
flowchart TD
    A[Participantes] --> B[Interface Web]
    B --> C[HTML, CSS e JavaScript]
    C <-->|google.script.run| D[Google Apps Script]
    D <--> E[Google Sheets]
    D <--> F[Google Drive]
    D <--> G[Properties Service]
    D --> H[Lock Service]
```

A aplicação utiliza uma arquitetura integrada ao ecossistema Google, dispensando a necessidade de contratação de uma infraestrutura dedicada de hospedagem e banco de dados para o contexto original do projeto.

### Front-end

Responsável pela apresentação visual, navegação, interatividade, animações e experiência dos participantes.

### Back-end

Responsável pelo processamento das informações, regras de negócio, gerenciamento de sessões, registros e controle da revelação.

### Camada de dados

O Google Sheets é utilizado para armazenar e organizar os registros da aplicação.

O Google Drive é utilizado para gerenciar recursos multimídia.

## Decisões de desenvolvimento

### Arquitetura de baixo custo

Utilização dos serviços do ecossistema Google para viabilizar uma aplicação web adequada à escala e às necessidades do projeto.

### Personalização contextual

Desenvolvimento de uma experiência específica para uma comunidade, considerando suas referências, identidade e trajetória compartilhada.

### Navegação narrativa

Substituição de uma estrutura convencional de menus por capítulos e marcadores de páginas.

### Controle dos registros

Implementação de regras para evitar registros duplicados, impedir que um participante registre a si mesmo como presenteado e controlar a disponibilização da revelação coletiva.

### Carregamento de recursos

Utilização de estratégias de carregamento sob demanda e armazenamento temporário de imagens na interface.

### Responsividade

Adaptação dos elementos visuais e da navegação a diferentes dimensões de tela.

### Ambientação sonora

Incorporação de controles de reprodução e volume, permitindo que os participantes personalizem a experiência musical.

---

## Competências exploradas

### Desenvolvimento

- Desenvolvimento de aplicações web.
- Desenvolvimento front-end e back-end.
- Programação em JavaScript.
- Integração de serviços.
- Modelagem e organização de dados.
- Automação de processos.
- Implementação de regras de negócio.

### Design e experiência

- Design de interfaces.
- Experiência do usuário (UX).
- Design emocional.
- Storytelling digital.
- Gamificação.
- Identidade visual.
- Design de interação.
- Responsividade.

### Produto

- Identificação de necessidades reais.
- Concepção de produtos digitais.
- Personalização da experiência.
- Desenvolvimento orientado ao contexto dos usuários.
- Validação qualitativa.
- Documentação de projetos.

---

## Aprendizados

O desenvolvimento deste projeto permitiu explorar como soluções digitais podem ir além da eficiência operacional e assumir também uma dimensão humana e afetiva.

A experiência reforçou a importância de compreender o contexto dos usuários, suas referências, suas histórias e suas necessidades antes de desenvolver uma solução tecnológica.

Também demonstrou como elementos aparentemente simples, como uma trilha sonora, uma escolha tipográfica ou uma metáfora visual, podem contribuir para a percepção de uma experiência digital.

A tecnologia, nesse contexto, não é o objetivo final, mas um instrumento para preservar vínculos, estimular interações e atribuir novos significados a uma tradição existente.

## Privacidade e código-fonte

A aplicação original foi desenvolvida para um grupo privado de participantes e contém elementos personalizados, informações pessoais e referências à história coletiva.

Por esse motivo, o código-fonte e o ambiente de produção são mantidos privados.

Este repositório possui finalidade exclusivamente documental e de portfólio, apresentando:

- O contexto e a concepção do projeto.
- As funcionalidades desenvolvidas.
- A identidade visual.
- As decisões de design.
- A arquitetura tecnológica.
- A experiência dos participantes.
- Os aprendizados do desenvolvimento.

A documentação pública não constitui uma distribuição do software nem uma versão de código aberto.

A divulgação de imagens e depoimentos identificáveis está condicionada à autorização dos respectivos participantes.

## Status do projeto

- [x] Concepção da proposta.
- [x] Desenvolvimento da identidade visual.
- [x] Desenvolvimento da aplicação.
- [x] Implementação das funcionalidades.
- [x] Utilização em contexto real.
- [x] Coleta de feedbacks iniciais.
- [x] Documentação do projeto.
- [x] Organização da galeria visual.

**Aplicação de uso privado, desenvolvida em 2026.**

---

## Autor

**Kaio Brauna**

Projeto pessoal desenvolvido a partir da interseção entre tecnologia, criatividade, literatura e relações humanas.

[Perfil no GitHub](https://github.com/kaiobrauna)

---

<p align="center">
  <i>Nem toda inovação precisa resolver um grande problema de mercado. Às vezes, ela pode simplesmente encontrar novas formas de cuidar daquilo que já é importante para nós.</i>
</p>

<h3 align="center">Ver-se em Versos</h3>

<p align="center">
  Histórias sem ponto final.
</p>

<p align="center">
  ✦ Mind the Gap ✦
</p>
