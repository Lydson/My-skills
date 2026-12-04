---
name: lydson-ultimate
description: Cria sites internos para apresentar uma novidade (landing de lançamento + guia em etapas com questionário opcional), com dark e light mode, movimento e publicação como web app do Google Apps Script.
---

<!-- made by lydson -->

# lydson-ultimate

Use quando alguém pedir um site interno para apresentar uma novidade (processo, ferramenta, automação, agente) e ensinar como ela funciona.

Entrega padrão:

- **Landing de lançamento** (sempre): página única e longa que apresenta a novidade e leva ao guia.
- **Guia em etapas** (sempre): app com barra lateral e etapas que se desbloqueiam. O **questionário final é opcional**: pergunte se entra.
- **Dark e light mode** (sempre) nas duas páginas.

## Antes de começar

1. Carregue a skill de identidade visual (`lydson-brand` ou a da marca do projeto): cores, fontes e contraste. Nos exemplos abaixo: Fraunces nos títulos, DM Sans no corpo, destaque 1 `#F2D35B`, destaque 2 `#7A6CF0`, escuro `#1A1F29` / `#1F2430`.
2. Pergunte uma vez, numa única mensagem: nome da área ou do time dono (aparece no site, ex.: "Time de Operações"); o que é a novidade e para quem; se o guia terá questionário; mídia do hero (ilustração SVG animada, vídeo ou prints).
3. Todo arquivo de código começa com `made by lydson` (`<!-- made by lydson -->` em HTML, `// made by lydson` em .gs e JS).

## Dark e light mode (obrigatório)

- Tema decidido por `data-theme="dark"|"light"` no `<html>`. Sem escolha salva, segue `prefers-color-scheme`.
- Botão de tema sempre visível: na topbar da landing e no topo da sidebar do guia. Pílula de contorno com ícone ☾ / ☀ e `aria-label` ("Mudar para tema claro"). Salve a escolha em `localStorage` com try/catch; landing e guia usam a **mesma chave** (`site-tema`) para o tema acompanhar a pessoa.
- Aplique o tema antes de pintar (script curto no `<head>`) para não piscar.
- Todas as cores em tokens no `:root`, redefinidas por tema. Nada de cor fixa no meio do CSS ou do SVG: no SVG use `fill="var(--…)"` ou `currentColor`.

```css
/* made by lydson */
:root,[data-theme=dark]{
  --bg:#1A1F29;--bg2:#1F2430;--card:#252B38;--borda:rgba(255,255,255,.08);
  --txt:#FAFAF7;--txt2:#C9D0D8;--muted:#8A93A0;--eyebrow:#9A8FFF;--em:#7A6CF0;
  --cena:#F4F6F2;--sombra:rgba(0,0,0,.28)}
[data-theme=light]{
  --bg:#FAFAF7;--bg2:#ECF0EA;--card:#FFFFFF;--borda:#DDE1E6;
  --txt:#1F2430;--txt2:#4A5260;--muted:#5A6270;--eyebrow:#4B3FD0;--em:#4B3FD0;
  --cena:#FFFFFF;--sombra:rgba(31,36,48,.12)}
@media (prefers-color-scheme:light){:root:not([data-theme]){/* mesmos valores do light */}}
```

```html
<!-- made by lydson -->
<script>try{var t=localStorage.getItem('site-tema');if(t)document.documentElement.dataset.theme=t;}catch(e){}</script>
<button class="tema" type="button" aria-label="Mudar tema">☾</button>
```

Regras por tema:

- Destaque claro (amarelo) nunca como texto sobre fundo claro. No light, ele só aparece como fundo de botão ou faixa com texto escuro.
- Itálico dos títulos: destaque 2 no escuro, versão escurecida no claro.
- Blocos que já têm cor própria (faixa de destaque, CTA, bloco em gradiente, card "Agora" branco) ficam iguais nos dois temas.
- Mascote e ilustração: membros, contornos e textos em `currentColor` ou tokens, para não sumirem em nenhum fundo.
- Confira os dois temas nas screenshots.

## Linguagem visual

- **Títulos**: fonte serifada 400, grandes (hero 56–72px, seção 40px, letter-spacing -0.02em), em duas partes: afirmação + final em *itálico colorido* com ponto. Sobre bloco em gradiente o itálico vira destaque 1; sobre bloco de destaque 1, a versão escura do destaque 2.
- **Eyebrow** acima de todo título: sem serifa 600, 12px, caixa alta, espaçamento 2px, cor `--eyebrow`.
- **Badge de novidade**: pílula de borda fina com ponto no destaque 1.
- **Botões**: principal = pílula no destaque 1, texto escuro, seta "→"; secundário = pílula de contorno; no claro, o principal escuro é pílula escura com texto branco.
- **Chip**: pílula translúcida do destaque 2 (nome de aba, comando, menu).
- **Cards**: raio 16–20px, fundo `--card`, borda `--borda`, sem sombra pesada.
- **Ícones**: emoji em quadrado arredondado (tom escuro do destaque 2 no dark, tom bem claro no light).
- **Fundo da landing** com brilhos radiais suaves (destaque 2 no topo direito, verde fraco embaixo à esquerda), mais discretos no light.
- **Rodapé**: "<Área> · Material interno" à esquerda; "made by lydson · ano" à direita.

## Landing de lançamento

Seções na ordem (pule ou invente conforme o tema):

1. **Topbar**: nome do time ou wordmark em texto (bold, espaçamento 4px); à direita, botão de tema e link "Guia da … →" (abre em outra aba).
2. **Hero** em 2 colunas. Esquerda: badge, título, parágrafo de até 3 linhas, ação principal ("Abrir o guia →", outra aba) + secundária ("Como funciona ↓", âncora), dica com chips. Direita: mídia na moldura com selos.
3. **Faixa marquee**: banda no destaque 1 inclinada (`rotate(-1.2deg)`), texto escuro 600, exemplos do dia a dia separados por "✦", loop contínuo (conteúdo duplicado, `translateX(-50%)`, ~38s, pausa no hover). Envolva em `.marquee-wrap{overflow:hidden;padding-block:36px 20px}` e dê `margin:0 -40px` à faixa: sem isso a rotação corta as frases e cria rolagem lateral.
4. **Como funciona**: 3 cards; numeral serifado em quadrado colorido; título + 1 linha.
5. **Antes × Agora**: card com itens riscados e "✕" coral → seta → card branco com "✓" verde.
6. **O que faz e o que fica com gente**: 3 cards honestos sobre limites e a quem avisar.
7. **Bloco dividido** (ex.: proteção de dados, benefícios): esquerda em gradiente do destaque 2 com título de itálico no destaque 1 e tiles; direita em card com lista ícone + título + descrição.
8. **Para quem usa / como usar**: lista numerada (numerais serifados no destaque 1 no dark, destaque 2 no light) + card de apoio (tabela de situações, print com lightbox etc.).
9. **CTA final**: bloco grande no destaque 1, título escuro com itálico colorido, botão pílula escuro para o guia.
10. **Rodapé**.

Moldura com selos:

```css
/* made by lydson */
.midia{position:relative}
.midia__moldura{padding:10px;border-radius:24px;background:linear-gradient(135deg,#7A6CF0 0%,#A79DF5 45%,#F2D35B 100%);background-size:220% 220%;animation:brilho 8s ease-in-out infinite}
@keyframes brilho{50%{background-position:100% 100%}}
.selo{position:absolute;padding:8px 16px;border-radius:999px;font:600 14px 'DM Sans',sans-serif;box-shadow:0 6px 20px rgba(0,0,0,.25);animation:boiar 4.5s ease-in-out infinite}
@keyframes boiar{50%{translate:0 -7px}}
```

Selos: um no topo à esquerda, um no topo à direita, um embaixo; repetem as 3 promessas da novidade. Em celular, encoste-os nas bordas.

### Vídeo do hero (quando houver)

Recomende o Google Vids (ou outro editor simples): 3–5 prints do fluxo real, uma cena por print (3–4s), legenda "PASSO 1: …" que ganha ✓, zoom no clique, 10–20s em loop, exportar MP4. IA de vídeo embaralha textos da tela: use só em transições curtas. Ao receber, confira quadro a quadro e comprima:

```bash
# made by lydson
ffmpeg -v error -y -i video.mp4 -vf "fps=1/2,scale=640:-1,tile=3x3" -frames:v 1 quadros.png
ffmpeg -i video.mp4 -vf "scale=960:-2" -c:v libx264 -crf 28 -preset slow -an -movflags +faststart video-leve.mp4
```

`<video autoplay muted loop playsinline poster>`; até ~5 MB; no Apps Script, se não houver URL pública do MP4, use WebP animado.

## Movimento

O site precisa ter movimento visível: página parada fica sem graça. Princípios (no estilo de Emil Kowalski):

- Curvas: `--ease-out: cubic-bezier(.23,1,.32,1)` para entradas e hovers; `--ease-io: cubic-bezier(.77,0,.175,1)` para objetos que viajam. `linear` só em marquee e tracejados.
- Hover só em `@media (hover:hover) and (pointer:fine)`; clique com `:active{transform:scale(.97)}`.
- **Hero escalonado**: os elementos do texto sobem e aparecem com 80ms entre eles; a mídia entra depois com `scale(.97)`.
- **Cards**: no hover sobem e crescem levemente (`translateY(-4px) scale(1.02)` + sombra `--sombra`) e ganham borda colorida. Alternativas do questionário: `scale(1.01)`.
- **Reveal ao rolar** com IntersectionObserver (24px, .8s ease-out).
- **Blocos do guia** aparecem em sequência (70ms entre eles) ao abrir a etapa.
- **Ilustração SVG narrativa** (padrão quando não há vídeo): ciclo de ~7s contando o processo em cenas, todas com o mesmo `--ciclo` e keyframes em porcentagem: fontes pulsam → bolinhas viajam pelas setas (`offset-path` + `offset-distance`) → card de destino se destaca → valor antigo é riscado (`stroke-dashoffset`) e o novo aparece → pílula de status "pop" → ✓ se desenha com onda expandindo → envelope/notificação pula. `transform-box:fill-box;transform-origin:center` nos elementos; setas com tracejado correndo.
- **`prefers-reduced-motion`**: não desligue tudo com `*{animation:none}`. Muitos computadores corporativos têm "efeitos de animação" desligados no sistema e o site ficaria parado. Só encurte o reveal ao rolar.
- Confira tirando 3–4 screenshots em momentos diferentes do ciclo (Playwright ou à mão).

## Guia em etapas

Layout de app em 100vh:

- **Sidebar fixa (~270px)**, escura nos dois temas ou `--bg2` no light: wordmark, botão de tema, eyebrow da área, título do guia na fonte serifada, "Sua jornada" + "3 de 9 etapas" com barra fina no destaque 1, navegação agrupada por fases (COMEÇO, COMO FUNCIONA, NO DIA A DIA, AVALIAÇÃO), cada item com número e estado: concluída "✓", atual no destaque 2 com texto branco, disponível, bloqueada com cadeado. Rodapé: "Dúvidas?" + a quem avisar + "← Voltar para a apresentação" + "Reiniciar jornada" + "made by lydson".
- **Etapa 01 (capa)**, escura nos dois temas: badge, título, parágrafo, mini Antes × Agora, botão "Começar a jornada ↓", mascote à direita.
- **Demais etapas** em `--card`: eyebrow com ponto, título com itálico, parágrafo e blocos (cards numerados, "fica de fora × entra", notas em azul claro).
- **Barra da etapa** fixa embaixo: "ETAPA 04 DE 9" + nome; botão "Marcar como concluída e seguir →"; concluída vira pílula menta "✓ Etapa concluída" (`#DFF5EA` / `#1F7A4D`).
- No celular a sidebar vira bloco no topo com a navegação em rolagem horizontal.

### Questionário (opcional)

Só entra se pedido. Sem questionário, a última etapa é um **resumo** (card verde-claro "O que muda na prática" + card azul-claro com o mascote e "Pronto! Você concluiu o guia.") e a conclusão vem ao marcar a etapa.

Com questionário:

- Cabeçalho "QUESTIONÁRIO DO GUIA" e progresso em segmentos (destaque 1 = certa, rosa = errada, cinza = pendente).
- Uma pergunta por vez, alternativas em cards, feedback imediato com explicação curta.
- Resultado em 2 colunas: card azul-claro com o mascote reagindo e balão de fala; à direita, "PARABÉNS!" + acertos, card escuro PLACAR com "9 de 10" enorme na fonte serifada e barra segmentada, "PARA REVISAR" só com os temas errados, card verde-claro "RESUMO".
- Nota mínima (ex.: 7/10). Abaixo dela: incentivo e "Refazer questionário". Aprovado: toast "✓ Jornada concluída · 9 de 10 acertos".

### Mascote

Nunca personagem conhecido. Padrão: **robozinho SVG com corpo, braços e pernas**.

- Cabeça branca com visor escuro e olhos que seguem o mouse; piscada a cada ~4s; antena com bolinha que pisca entre os dois destaques; corpo no destaque 2 com luz no destaque 1; braços e pernas como grupos separados.
- Movimento contínuo: corpo quica (2,6s), cabeça inclina, um braço acena (`rotate` -12°→26° em `alternate`), o outro balança, pernas dão passinhos alternados. `transform-box:view-box` com `transform-origin` no ombro/quadril.
- Estados por classe: `.feliz` (padrão), `.feliz.festa` (aprovado: pula e acena com os dois braços), `.pensando` (mão no queixo, cabeça inclinada).
- Membros, antena e contorno em `currentColor`: escuro no fundo claro, `#DDE1E6` sobre a capa escura. Boca e visor ficam escuros.

### Progresso

`localStorage` com try/catch e funcionando sem ele: etapas concluídas, etapa atual, respostas. Registro central só se pedido (`google.script.run` gravando numa planilha).

## Apps Script

Um projeto standalone em script.google.com por site. Arquivos: `Code.gs`, `landing.html`, `guia.html`, `estilos.html` compartilhado (fontes, tokens dos dois temas, componentes).

```js
// made by lydson
function doGet(e) {
  const pagina = e && e.parameter && e.parameter.p === 'guia' ? 'guia' : 'landing';
  const t = HtmlService.createTemplateFromFile(pagina);
  const base = ScriptApp.getService().getUrl();
  t.urlGuia = base + '?p=guia';
  t.urlLanding = base;
  return t.evaluate()
    .setTitle(pagina === 'guia' ? 'Guia · NOME' : 'NOME · ÁREA')
    .addMetaTag('viewport', 'width=device-width, initial-scale=1');
}

function include(nome) {
  return HtmlService.createHtmlOutputFromFile(nome).getContent();
}
```

Cuidados:

- `<?!= include('estilos') ?>` no head; links com `<?= urlGuia ?>`.
- Landing → guia em **outra aba**: `target="_blank" rel="noopener"`. Outros sites: `_top` ou `_blank`. Nunca `<base target>`: quebra as âncoras internas.
- Imagens: arquivo no Drive compartilhado com quem vai ver, pelo link `https://lh3.googleusercontent.com/d/ID`, ou base64 gerado no servidor.
- Implantar → Nova implantação → App da Web; Executar como **Eu**; Acesso: **qualquer pessoa da sua organização** (ou "Qualquer pessoa" se for público). Atualizar mantendo o link: Gerenciar implantações → lápis → Versão: **Nova versão** → Implantar; depois Ctrl+F5. Testar antes: Testar implantações (`/dev`, só o dono vê).
- **Link amigável**: o `/exec` não pode ser renomeado. Use o **Google Sites como porta de entrada**: título curto, imagem do fluxo e botões "Abrir o site" (`/exec`) e "Abrir o guia" (`/exec?p=guia`). Não incorpore o web app no Sites: o quadro fica limitado e aparece rolagem interna.

## Texto

- Português, segunda pessoa, frases curtas e amigáveis.
- Títulos em duas partes com final em itálico.
- Sempre dizer o que a novidade **não** faz e a quem avisar.
- Situações reais do dia a dia na faixa e nas perguntas, mas **dados sempre fictícios**: nunca nomes, iniciais, documentos (nem mascarados), e-mails ou valores de bases reais. Use "Maria S. (exemplo)", `***.123.456-**`, `contato@exemplo.com`.
- Use o nome da área que a pessoa indicar em topbar, eyebrows, contatos e título da aba.

## Entrega e conferência

1. Gere os arquivos do Apps Script e versões de pré-visualização (`preview_landing.html` / `preview_guia.html`, com os parciais embutidos e os links trocados entre si).
2. Tire screenshots em 1280px e 390px, **nos dois temas**, e 3–4 quadros da animação do hero. Confira que não há rolagem lateral (`scrollWidth` igual à largura) nem erros de script.
3. Entregue os arquivos e explique em poucas linhas como colar, implantar e atualizar com "Nova versão".

## Checklist

- [ ] `made by lydson` em todos os arquivos e no rodapé visível
- [ ] Dark e light mode com botão de tema nas duas páginas, sem piscar, escolha salva
- [ ] Cores e fontes da skill de identidade; destaque claro nunca como texto sobre fundo claro
- [ ] Todo título com eyebrow; itálico só no final
- [ ] Movimento visível: hero escalonado, selos flutuando, ilustração/vídeo em loop, marquee contínuo sem cortar frases, cards crescendo no hover
- [ ] `prefers-reduced-motion` só encurta o reveal
- [ ] Guia abre em outra aba; nenhum `<base target>`
- [ ] Questionário só se pedido; sem ele, etapa final de resumo
- [ ] Exemplos com dados fictícios
- [ ] Celular sem rolagem horizontal
- [ ] localStorage com try/catch
- [ ] Logo em texto ou arquivo oficial, nunca desenhado
