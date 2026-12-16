# RS Studio — Identidade visual

Versão 2.0 — 16/12/2026

Guia oficial da identidade visual da RS Studio. A referência de implementação é o [CSS da landing page](../../src/style.css) na revisão ed6901af2536b79d0db8852e19e91b3a6e408dc0. Consulte os [tokens](design-tokens.css), a [paleta visual](color-palette.png) e o [histórico](changelog.md).

## Direção visual
Digital Gateway: tecnologia, criatividade e funcionalidade. Base azul profunda, superfícies intermediárias, secções claras contrastantes e destaques luminosos. Texturas digitais discretas, hierarquia clara e respiro visual.

| Cor | HEX | RGB | Token | Função |
|---|---|---|---|---|
| Deep Blue | #010E26 | 1, 14, 38 | --rs-deep | Fundo principal, texto escuro |
| Studio Blue | #284969 | 40, 73, 105 | --rs-blue | Cards, portfólio |
| Electric Blue | #02A9F7 | 2, 169, 247 | --rs-electric | CTA, foco, destaque |
| Sky Blue | #88D6FA | 136, 214, 250 | --rs-sky | Hover, categorias, ícones |
| Ice Blue | #D4F0FC | 212, 240, 252 | --rs-ice | Texto claro, fundo claro |

Nomes descritivos são convenções documentais; tokens e valores são originais.

## Aplicação
Header, hero, serviços, processo e rodapé: Deep. Sobre e contacto: Ice com texto Deep. Portfólio e cards: Studio com texto Ice. CTA: Electric com texto Deep; hover Sky. Filtros ativos: Ice com texto Deep. Modal: Ice, títulos Deep, texto Studio. Hero: `radial-gradient(ellipse at 78% 30%, rgb(2 169 247 / 14%), transparent 38%)` sobre Deep. O hero usa partículas decorativas com máscara linear. Serviços usam uma textura de rede. Preservar a leitura sobre ambas as texturas. Branco, preto e RGB auxiliares são utilitários, não cores institucionais adicionais.

## Acessibilidade
Contrastes calculados para cores sólidas:

| Par | Razão |
|---|---|
| Deep / Studio | 2,06:1 |
| Deep / Electric | 7,34:1 |
| Deep / Sky | 11,95:1 |
| Deep / Ice | 16,18:1 |
| Studio / Electric | 3,57:1 |
| Studio / Sky | 5,81:1 |
| Studio / Ice | 7,86:1 |
| Electric / Sky | 1,63:1 |
| Electric / Ice | 2,20:1 |
| Sky / Ice | 1,35:1 |

WCAG AA: texto normal 4,5:1; texto grande e componentes relevantes 3:1. Preferir Deep sobre Ice, Electric ou Sky; Ice sobre Deep ou Studio. Electric sobre Studio não serve para texto normal. Electric sobre Ice não serve para texto, mesmo grande. Dívida técnica observada no CSS: os destaques dos títulos de Sobre e Contacto usam Electric sobre Ice, abaixo de 3:1. Na mesma superfície, o foco global dos ícones de perfil e a borda de seleção das miniaturas do modal também usam Electric. O contorno de foco dos CTAs de Contacto usa Studio e tem contraste superior. Verificar contraste sobre imagens e transparências, foco visível, estados não dependentes apenas de cor e movimento reduzido.

## Tipografia e geometria
Títulos: Oxanium (500/600/700); corpo: system-ui, Segoe UI, Roboto, sans-serif. Corpo base 18px desktop e 16px mobile/tablet. Títulos line-height 1.15. Botões raio 8px; cards 12px; CTA altura mínima 52px. Escala de espaçamento: 4, 8, 12, 16, 24, 32, 48, 64, 96px. Cards padding 24–32px. As secções usam padding vertical fluido de 48–96 px, com regras próprias para o hero. A hierarquia parte de um H1 no hero, H2 por secção e H3 nos cartões. O foco global usa contorno Electric de 3 px. Os filtros têm foco Ice e estado selecionado assinalado por aria-pressed. A media query de movimento reduzido suprime as transformações interativas. Adaptar densidade ao contexto e preservar respiro vertical.

## Logotipo
Preservar geometria e proporções do Digital Gateway. SVG claro horizontal usado no site: `src/assets/logo_RS_studio_claro_horizontal.svg`, com Ice e Sky. Usar sobre fundo escuro. Não redesenhar, distorcer ou recolorir automaticamente. As quatro variantes verticais fornecidas pelo responsável da marca são preservadas sem alterações:

| Ativo | Cores | Aplicação |
|---|---|---|
| [logo-light.svg](logos/logo-light.svg) | #D4F0FC, #88D6FA | Fundos escuros |
| [logo-dark.svg](logos/logo-dark.svg) | #010E26, #003C99 | Fundos claros |
| [logo-white.svg](logos/logo-white.svg) | #FFFFFF | Monocromático sobre fundo escuro |
| [logo-black.svg](logos/logo-black.svg) | #000000 | Monocromático sobre fundo claro |

O azul #003C99 é exclusivo da variante escura fornecida; não integra os cinco tokens da interface. Branco e preto são variantes monocromáticas. Não recolorir os SVGs para forçar correspondência com os tokens. A versão horizontal existente no site permanece inalterada. Tipografia do logotipo não se confunde com tipografia da interface.

## Fluxo para agentes
1. Ler este guia, tokens e changelog antes de desenhar ou implementar.
2. Prototipar com tokens; validar hierarquia, responsividade, contraste e estados antes de implementar. Usar Paper quando disponível.
3. Preservar decisões aprovadas; não substituir cores, tipografia ou composição durante auditorias sem justificar e obter aprovação.
4. Testar desktop/mobile, foco, hover, estados ativos e movimento reduzido; comparar com referência aprovada.
5. Documentar mudanças no changelog, versionar por tarefa concluída e manter tokens e guia sincronizados. Em conflito com código publicado, investigar e registrar antes de modificar.

Escopo: guia e tokens iniciais, não biblioteca completa de componentes.
