# Assets de marca — Movune

Todos os vetores foram reconstruídos como geometria SVG, com o símbolo de traço contínuo: círculo aberto + `M` interno conectado. A identidade é institucional e multivertical; não há mensagem ou elemento de saúde.

## Uso rápido

- `logo-horizontal.svg`: assinatura padrão sobre fundos claros.
- `logo-horizontal-on-dark.svg`: assinatura para fundos escuros.
- `logo-horizontal-black.svg` e `logo-horizontal-white.svg`: aplicações em uma só cor.
- `mark.svg`, `mark-white.svg`, `mark-black.svg`: símbolo isolado para navegação, avatares e espaços compactos.
- `logo-stacked.svg`: assinatura para capas, materiais verticais e espaços estreitos.
- `favicons/favicon.svg`: favicon vetorial, com bloco Brand 500 e símbolo branco.
- `favicons/favicon.ico`, `favicon.svg` e `*.png`: ícones para navegadores e atalhos; o `.ico` reúne 16, 32 e 48 px.
- `app-icons/`: ícones quadrados para PWA. Prefira `icon-maskable` quando a plataforma solicitar um ícone maskable.

Inclua Manrope para wordmarks e títulos e Inter para a interface. Os SVGs usam `Manrope, Arial, sans-serif` como pilha de fallback; carregue Manrope no projeto para a forma aprovada do wordmark. Nenhum arquivo de fonte é distribuído aqui.

## Tokens

| Token | Valor | Uso |
|---|---|---|
| Brand 50 | `#ECFDF9` | superfícies de destaque claras |
| Brand 500 | `#0F9F8F` | cor principal e ações |
| Brand 600 | `#0B8176` | hover e estados ativos |
| Brand 700 | `#09685F` | contraste e estados pressionados |
| Ink | `#18201E` | wordmark e texto escuro |

`tokens.css` disponibiliza os mesmos valores como variáveis CSS.

## Exemplo HTML

```html
<link rel="icon" href="/assets/brand/movune/favicons/favicon.svg" type="image/svg+xml">
<img src="/assets/brand/movune/logo-horizontal.svg" alt="Movune" width="260" height="64">
```
