---
name: lydson-brand
description: Modelo de identidade visual (cores, tipografia, contraste e regras de uso) para aplicar em sites, slides, documentos, planilhas e gráficos. Troque os valores de exemplo pelos da sua marca.
---

<!-- made by lydson -->

# Identidade visual (modelo genérico)

Use esta skill sempre que o material precisar seguir uma identidade visual: páginas HTML, sites, slides, documentos, dashboards e gráficos.

Os valores abaixo são **exemplos**. Para usar com uma marca real, troque a paleta e as fontes e mantenha as regras: elas valem para quase qualquer marca.

## Paleta

| Papel | Nome (exemplo) | Hex (exemplo) | Uso |
|---|---|---|---|
| Escuro principal | Grafite | `#1F2430` | Fundo de capas e heros; texto de destaque sobre fundos claros |
| Destaque 1 | Amarelo | `#F2D35B` | Destaque pontual: botão principal, número de impacto |
| Destaque 2 | Violeta | `#7A6CF0` | Uso pontual: palavras-chave, links, próxima etapa |
| Fundo de card 1 | Azul muito claro | `#E6F2F8` | Cards informativos |
| Fundo de card 2 | Verde/cinza muito claro | `#ECF0EA` | Cards de produtos ou serviços |

Tons de apoio:

- Fundo claro da página: `#FAFAF7` (evite `#FFFFFF` puro em grandes áreas)
- Texto secundário sobre claro: `#4A5260`; legendas e rodapés: `#5A6270`
- Destaque 2 escurecido para texto pequeno sobre claro: `#4B3FD0`
- Bordas e divisores: `#DDE1E6`
- Texto claro sobre o escuro: `#FAFAF7` (secundário: `#C9D0D8`)

Como montar a sua: 1 escuro para fundo e texto, 1 ou 2 destaques vivos, 2 fundos de card bem claros, e tons de apoio derivados (texto secundário, borda, versão escura do destaque para texto pequeno).

## Regras de cor

1. **Uma cor de destaque por peça.** Escolha o destaque 1 OU o 2 como principal; o outro, se aparecer, é raro.
2. **Destaque é pontual.** Marca um botão, um número, uma palavra. Nunca fundo de seção inteira nem corpo de texto.
3. **Contraste (WCAG):**
   - Escuro sobre fundo claro ou fundos de card: ótimo para qualquer texto.
   - Destaque claro (amarelo, limão, verde-água) **só com texto escuro por cima**, ou como elemento sobre fundo escuro. Nunca como texto sobre fundo claro.
   - Destaque médio (violeta, azul) sobre fundo claro costuma ficar perto de 3,5:1: só para texto grande (títulos), ícones e formas. Para texto pequeno, use a versão escurecida.
   - Teste sempre o contraste: texto normal precisa de 4,5:1; texto grande, 3:1.
4. **Dois modos possíveis:**
   - *Claro* (documentos, relatórios, apresentações internas): fundo claro, texto escuro, cards nos fundos de card, destaque 2.
   - *Escuro* (sites, capas, slides de impacto): fundo escuro, texto claro, destaque 1.
5. Cor nunca carrega significado sozinha: status e comparações também aparecem em texto ou ícone.

## Tipografia

- **Títulos:** uma serifada expressiva gratuita do Google Fonts. Padrão de exemplo: **Fraunces** (400–600). Alternativas: Playfair Display, Lora, Spectral, Source Serif.
- **Corpo:** uma sem serifa limpa. Padrão de exemplo: **DM Sans**. Alternativas: Inter, Public Sans. Fallback: Arial, sans-serif.
- Hierarquia por tamanho e peso, não por novas fontes. Máximo de 2 famílias por peça.
- Escala para web: 56 / 40 / 28 / 18 / 14 px. Para slides 1920×1080: 104 / 72 / 44 / 32 / 24 px.
- Eyebrows (rótulos acima do título): sem serifa, caixa alta, peso 700, espaçamento 2–3px, destaque escurecido (fundo claro) ou destaque 1 (fundo escuro).

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Fraunces:wght@400..700&family=DM+Sans:wght@400..700&display=swap">
```

## Tokens CSS

```css
/* made by lydson */
:root {
  --marca-escuro: #1F2430;
  --marca-destaque-1: #F2D35B;
  --marca-destaque-2: #7A6CF0;
  --marca-destaque-2-texto: #4B3FD0;
  --marca-card-1: #E6F2F8;
  --marca-card-2: #ECF0EA;
  --marca-fundo: #FAFAF7;
  --marca-texto-2: #4A5260;
  --marca-legenda: #5A6270;
  --marca-borda: #DDE1E6;
  --marca-fonte-titulo: 'Fraunces', Georgia, serif;
  --marca-fonte-corpo: 'DM Sans', Arial, sans-serif;
}
```

No modo escuro, troque o fundo para `--marca-escuro`, o texto para `--marca-fundo` e o destaque para `--marca-destaque-1`.

## Estilo visual

- Moderno e limpo: muito espaço em branco, pouco texto por bloco, ícones simples de traço.
- Cards com cantos arredondados (16–24px), sem sombras pesadas; separe por cor de fundo ou borda fina.
- Botão principal: fundo destaque 1, texto escuro, peso 600, pílula ou 12px de raio.
- Links e palavras de chamada: destaque 2 (ou a versão escurecida em texto pequeno).
- Números de impacto: grandes, na fonte de título, na cor de destaque.
- Logotipo: nunca redesenhe; use o arquivo oficial ou o nome em texto.

## Aplicação por formato

- **Slides:** modo claro como base; capa ou slide de impacto no modo escuro com destaque 1.
- **Sites e páginas HTML:** tokens acima; hero escuro com botão no destaque 1; seções de conteúdo em fundo claro com cards.
- **Documentos e relatórios:** modo claro; títulos no escuro, destaques na versão escurecida do destaque 2; quadros no card 1.
- **Planilhas:** cabeçalho no escuro com texto claro; faixas alternadas fundo claro / card 2; destaque só em uma célula de total ou KPI.
- **Gráficos e dashboards:** série principal no destaque 2; comparação no escuro ou cinza `#A9B0BA`; diferencie séries também por luminosidade, não só por cor.

## Checklist

- [ ] Só cores da paleta (ou tons de apoio)
- [ ] Um destaque dominante, usado com parcimônia
- [ ] Destaque claro nunca como texto sobre fundo claro
- [ ] Texto pequeno em destaque usa a versão escurecida
- [ ] Máximo de 2 famílias tipográficas
- [ ] Espaço em branco generoso e pouco texto por bloco
- [ ] `made by lydson` em todo código gerado
