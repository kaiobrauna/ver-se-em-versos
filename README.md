
# 📖 Ver-se em Versos

### Histórias sem ponto final.

> Uma experiência digital sobre literatura, amizade, memória e pertencimento.

![Google Apps Script](https://img.shields.io/badge/Google%20Apps%20Script-4285F4?style=flat-square&logo=google)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-34A853?style=flat-square&logo=googlesheets&logoColor=white)
![Versão](https://img.shields.io/badge/Versão-2.5.5-870c23?style=flat-square)

---

## Sobre o projeto

**Ver-se em Versos** é uma aplicação web de amigo oculto literário que integra storytelling, gamificação, design emocional e memória afetiva.

O projeto nasceu de uma tradição entre amigos que, mesmo vivendo em diferentes regiões do Brasil, encontraram na literatura uma maneira de permanecer conectados.

Mais do que organizar uma troca de presentes, a aplicação propõe uma experiência digital imersiva, construída a partir de uma história compartilhada.

## A origem

Durante três anos, estudamos e vivemos juntos na Escola Sesc de Ensino Médio, uma instituição com regime de internato que reuniu estudantes de diferentes regiões do Brasil.

Após a conclusão do ensino médio, muitos retornaram aos seus estados de origem. A distância geográfica passou a fazer parte das nossas vidas, mas a amizade permaneceu.

Como forma de preservar esses vínculos, criamos uma tradição anual: nosso amigo oculto de livros.

A cada edição, realizamos um sorteio, compartilhamos nossos desejos literários, compramos livros e os enviamos para diferentes lugares do país.

Somente quando todos recebem seus presentes, nos reunimos virtualmente para a grande revelação.

Em 2026, decidi transformar essa tradição em uma experiência digital personalizada.

Assim nasceu o Ver-se em Versos.

## O desafio

Como utilizar a tecnologia para fortalecer vínculos afetivos entre pessoas que compartilham uma história, mas vivem geograficamente distantes?

O desafio não consistia apenas em organizar informações ou automatizar processos.

Era necessário construir uma experiência capaz de despertar sentimentos de nostalgia, conforto, reconhecimento e pertencimento.

## A solução

A aplicação foi concebida a partir da metáfora de um livro interativo, no qual cada participante percorre diferentes capítulos de uma história coletiva.

A experiência combina:

- Identidade visual inspirada em livros e memórias.
- Navegação por capítulos.
- Elementos de gamificação.
- Trilha sonora.
- Retratos personalizados em pixel art.
- Correspondências anônimas.
- Referências à trajetória compartilhada pelos participantes.

Cada elemento foi pensado para aproximar os usuários emocionalmente, mesmo diante da distância física.

## Funcionalidades

| Funcionalidade | Descrição |
| --- | --- |
| Acesso individual | Ambiente personalizado para cada participante. |
| Prólogo | Introdução narrativa à experiência e à história do grupo. |
| Meu sorteio | Registro do resultado do sorteio realizado pelo grupo e consulta das informações do presenteado. |
| Biblioteca de desejos | Consulta aos livros desejados pelos participantes. |
| Galeria de personagens | Retratos em pixel art e títulos literários personalizados. |
| Correspondências | Envio e recebimento de mensagens anônimas entre participantes. |
| Meus palpites | Dinâmica de adivinhação sobre os amigos ocultos. |
| Revelação | Descoberta coletiva dos resultados e conferência dos palpites. |
| Trilha sonora | Ambientação musical integrada à experiência. |
| Painel administrativo | Monitoramento dos registros e gerenciamento da revelação. |
| Interface responsiva | Adaptação da experiência a computadores e dispositivos móveis. |

## Design e experiência do usuário

O desenvolvimento foi orientado por quatro dimensões principais:

### Design emocional

Utilização de elementos visuais, sonoros e narrativos para despertar emoções e memórias afetivas.

### Storytelling

Organização da experiência em capítulos, transformando a navegação em uma jornada narrativa.

### Gamificação

Incorporação de elementos lúdicos, palpites, personagens e descobertas para estimular a participação.

### Pertencimento

Personalização da experiência a partir da identidade, das referências e da história compartilhada pelo grupo.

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

## Arquitetura

```mermaid
flowchart TD
    A[Participantes] --> B[Interface Web]
    B --> C[HTML, CSS e JavaScript]
    C <-->|google.script.run| D[Google Apps Script]
    D <--> E[Google Sheets]
    D <--> F[Google Drive]
    D <--> G[Properties Service]
```

A aplicação utiliza uma arquitetura integrada ao ecossistema Google, dispensando a necessidade de contratação de uma infraestrutura dedicada de hospedagem e banco de dados para o contexto original do projeto.

## Percepção dos usuários

Os primeiros acessos ao aplicativo foram acompanhados por manifestações espontâneas de emoção, nostalgia e identificação com a experiência.

Os feedbacks iniciais apontaram especialmente para:

- A capacidade da trilha sonora de despertar emoções.
- O reconhecimento das referências à história do grupo.
- A sensação de imersão na narrativa.
- A valorização dos detalhes e da personalização.
- A percepção do aplicativo como uma forma de preservar memórias coletivas.

Esses relatos constituem evidências qualitativas da experiência inicial dos participantes, não uma avaliação quantitativa de satisfação ou usabilidade.

## Competências exploradas

- Desenvolvimento de aplicações web.
- Desenvolvimento front-end e back-end.
- Design de interfaces.
- Experiência do usuário (UX).
- Design emocional.
- Storytelling digital.
- Gamificação.
- Modelagem e organização de dados.
- Automação de processos.
- Integração de serviços.
- Desenvolvimento de produtos digitais.
- Validação qualitativa com usuários reais.

## Aprendizados

O desenvolvimento deste projeto permitiu explorar como soluções digitais podem ir além da eficiência operacional e assumir também uma dimensão humana e afetiva.

A tecnologia, nesse contexto, não é o objetivo final, mas um instrumento para preservar vínculos, estimular interações e atribuir novos significados a uma tradição existente.

## Privacidade e publicação

A aplicação original foi desenvolvida para um grupo privado de participantes.

Este repositório tem finalidade de documentação e portfólio. Informações pessoais, credenciais, identificadores de serviços privados e recursos de uso restrito não serão disponibilizados publicamente.

A versão demonstrativa do código está em preparação.

## Status do projeto

- Aplicação original desenvolvida.
- Utilização em contexto real.
- Feedbacks iniciais coletados.
- Documentação pública em construção.
- Versão demonstrativa em preparação.

## Autor

**Kaio Brauna**

Projeto pessoal desenvolvido a partir da interseção entre tecnologia, criatividade, literatura e relações humanas.

---

> Nem toda inovação precisa resolver um grande problema de mercado. Às vezes, ela pode simplesmente encontrar novas formas de cuidar daquilo que já é importante para nós.

**Ver-se em Versos — histórias sem ponto final.**
