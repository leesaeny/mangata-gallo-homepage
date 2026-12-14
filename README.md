# Mangata & Gallo | Fine Jewelry

Página inicial responsiva para uma joalheria fictícia, desenvolvida como projeto final do curso **HTML and CSS in Depth**, da Meta, pela Coursera.

[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Visualizar%20projeto-222222?style=for-the-badge&logo=github)](https://leesaeny.github.io/mangata-gallo-homepage/)

**HTML5 · CSS3 · Flexbox · Design responsivo**

**Avaliação acadêmica: 100% (5/5 pontos).**

## Sobre o projeto

Mangata & Gallo é uma joalheria fictícia de Austin, Texas, especializada em joias clássicas para noivados, casamentos e aniversários. O desafio foi traduzir o briefing fornecido pelo curso em uma página inicial que transmitisse elegância e valorizasse os produtos.

O projeto integra a formação Meta Front-End Developer Professional Certificate e foi desenvolvido sem JavaScript, frameworks ou ferramentas de build.

## Prévia

### Desktop (1440 × 873)

<img src="docs/screenshots/desktop-full.png" width="80%" alt="Desktop">

### Tablet (820 × 795)

<img src="docs/screenshots/tablet-full.png" width="60%" alt="Tablet">

### Mobile (390 × 795)

<img src="docs/screenshots/mobile-full.png" width="40%" alt="Mobile">

## Requisitos e implementação

| Requisito | Implementação |
| --- | --- |
| Cabeçalho | Logotipo com link para a página inicial |
| Navegação | Menu Home, Jewelry, About e Contact |
| Banner promocional | Hero de largura integral com fotografia, título e texto |
| Conteúdo principal | Três seções: Engagement, Weddings e Anniversaries |
| Rodapé | Duas colunas com logotipo e copyright |
| HTML semântico | `header`, `nav`, `main`, `section` e `footer` |
| Layout e efeitos CSS | Flexbox, gradiente, transparência e pseudoclasses |
| Responsividade | Media query com breakpoint de 768px |

## Decisões de design e desenvolvimento

### Identidade visual

A proposta combina tons neutros, fotografias com fundos escuros e tipografia clássica para valorizar as joias. A fonte Bodoni Moda foi escolhida para os títulos por seu caráter elegante, enquanto Jost foi utilizada nos textos de conteúdo para favorecer a leitura.

### Layout e responsividade

A implementação segue uma abordagem desktop-first. O Flexbox organiza o cabeçalho, o hero, as seções e o rodapé. O conteúdo central possui largura máxima de 1200px, enquanto o hero ocupa toda a largura disponível.

Em telas de até 768px, as três seções passam a ser exibidas verticalmente e o espaçamento dos links é reduzido. As imagens das seções preservam suas proporções com largura fluida e altura automática. A fotografia do hero utiliza `background-size: cover`, permitindo preencher a área sem distorção, com recorte conforme a proporção da tela.

### Navegação e posicionamento

O cabeçalho e a navegação utilizam `position: sticky` para permanecerem disponíveis durante a rolagem. O `z-index` controla a ordem de sobreposição. As alturas são definidas por propriedades personalizadas em `:root` e reutilizadas com `var()` e `calc()`.

### Interação e contraste

A fotografia do hero recebe uma sobreposição escura com `linear-gradient` para favorecer a leitura. A navegação utiliza fundo semitransparente e os links possuem estados de `:hover` e `:focus-visible`.

## Acessibilidade

Foram incorporados elementos semânticos, hierarquia de títulos, declaração do idioma (`lang="en"`), textos alternativos descritivos nas imagens de conteúdo e indicadores visuais de foco nos links. Essas práticas não constituem uma auditoria completa de acessibilidade.

## Verificações visuais

As capturas foram produzidas no modo responsivo do Chrome DevTools, no início e ao final da rolagem da página.

| Viewport (px) | Layout observado | Evidências |
| --- | --- | --- |
| 1440 × 873 | Três colunas | [Início](docs/screenshots/desktop-top.png) · [Final](docs/screenshots/desktop-bottom.png) |
| 820 × 795 | Três colunas | [Início](docs/screenshots/tablet-top.png) · [Final](docs/screenshots/tablet-bottom.png) |
| 390 × 795 | Uma coluna | [Início](docs/screenshots/mobile-top.png) · [Final](docs/screenshots/mobile-bottom.png) |

Nas resoluções registradas, observam-se adaptação das colunas, preservação aparente das proporções das imagens, permanência do cabeçalho durante a rolagem e adaptação do rodapé.

**Ponto de melhoria identificado:** na captura mobile ao final da rolagem, o fundo semitransparente da navegação permite a sobreposição visual dos textos do conteúdo e do menu. Recomenda-se aumentar a opacidade e repetir a verificação de contraste.

As evidências são verificações visuais pontuais em ambiente emulado. Testes em dispositivos físicos, outros navegadores, larguras próximas ao breakpoint, navegação por teclado e tecnologias assistivas ainda não estão documentados.

## Estrutura do projeto

```text
.
├── assets/
│   ├── images/
│   │   ├── jewelry-principal.jpg
│   │   ├── jewelry1.jpg
│   │   ├── jewelry2.jpg
│   │   └── jewelry3.jpg
│   └── logo/
├── css/
│   └── styles.css
├── docs/
│   └── screenshots/
│       ├── desktop-top.png
│       ├── desktop-bottom.png
│       ├── tablet-top.png
│       ├── tablet-bottom.png
│       ├── mobile-top.png
│       └── mobile-bottom.png
├── .gitignore
├── index.html
└── README.md
```

## Como executar localmente

```bash
git clone https://github.com/leesaeny/mangata-gallo-homepage.git
cd mangata-gallo-homepage
```

Abra `index.html` no navegador. Não é necessário instalar dependências ou executar um processo de build. Uma conexão com a internet é necessária para carregar as fontes do Google Fonts; o CSS inclui fontes alternativas.

## Avaliação acadêmica

O projeto obteve **5/5 pontos (100%)** na avaliação final do curso HTML and CSS in Depth, na Coursera. A nota corresponde à atividade acadêmica e não representa certificação de conformidade com padrões de acessibilidade ou qualidade de produção.

## Escopo e limitações

Esta é uma página inicial estática, não uma loja virtual funcional. Os links Jewelry, About e Contact são demonstrativos (`href="#"`). Não há catálogo funcional, carrinho, checkout, backend ou formulários. Os efeitos de interação são implementados em CSS, sem animações ou transições.

## Créditos e referências

**Briefing e identidade visual:** materiais didáticos do curso [HTML and CSS in Depth](https://www.coursera.org/learn/html-and-css-in-depth), da Meta, na Coursera.

**Tipografia:** [Bodoni Moda](https://fonts.google.com/specimen/Bodoni+Moda) e [Jost](https://fonts.google.com/specimen/Jost), disponíveis no Google Fonts.

**Fotografias:** referências fornecidas a partir do Unsplash.

| Fotografia | Fonte |
| --- | --- |
| Anel com pedras verdes (hero) | [Unsplash](https://unsplash.com/photos/a-gold-ring-with-green-gems-on-wood-o3Ho0TigFjM) |
| Anéis sobre superfície escura | [Unsplash](https://unsplash.com/photos/silver-diamond-studded-ring-on-black-surface-FsuqRsukQRA) |
| Anel sobre pedra cinza | [Unsplash](https://unsplash.com/photos/silver-diamond-ring-on-gray-stone-RFIpITqnaZw) |
| Anel dourado sobre carvão | [Unsplash](https://unsplash.com/photos/gold-ring-on-dark-charcoal-VdfSDjNkgqg) |

Consulte a [licença do Unsplash](https://unsplash.com/license) para as condições de utilização das fotografias.

## Direitos autorais e finalidade educacional

Mangata & Gallo é uma empresa fictícia. Este projeto tem finalidade educacional e de demonstração de competências profissionais, sem finalidade comercial.

O código HTML e CSS foi desenvolvido por Lee Saeny Martins. Os logotipos foram fornecidos nos materiais didáticos da Meta e os direitos sobre os recursos de terceiros permanecem com seus respectivos titulares.

O curso incentiva a utilização do projeto no portfólio dos estudantes. A autorização específica para redistribuição pública dos arquivos originais dos logotipos não foi confirmada. A disponibilização deste projeto não concede licença sobre recursos de terceiros.

## Autoria

**Lee Saeny Martins**

[GitHub](https://github.com/leesaeny)
