---
name: emil-animacoes
description: Princípios de animação e "feel" de interface inspirados no trabalho de Emil Kowalski (design engineer, criador do Sonner e do Vaul). Use ao criar, revisar ou ajustar animações em sites, componentes e páginas HTML.
---

<!-- made by lydson -->

# Animações com bom gosto (inspirado em Emil Kowalski)

Resumo em português, com minhas palavras, das ideias de Emil Kowalski sobre animação de interface. Não é o texto original dele. Para ir à fonte, veja as referências no fim.

## A pergunta antes de tudo

Toda animação precisa ter um **motivo**: mostrar de onde algo veio, confirmar uma ação, explicar uma mudança de estado ou dar personalidade num momento raro. Se não tem motivo, tire. Muitas vezes a melhor animação é a que você remove.

Pense em **frequência de uso**:

| Com que frequência a pessoa vê | O que fazer |
|---|---|
| Centenas de vezes por dia (atalho de teclado, menu de comandos, digitação) | Nenhuma animação. Instantâneo. |
| Várias vezes por dia (abrir menu, dropdown, tooltip, toast) | Animação curta e discreta. |
| Às vezes (modal, drawer, troca de página) | Animação normal. |
| Raramente (primeira visita, onboarding, conquista, landing) | Pode ter mais personalidade. |

Ações disparadas pelo teclado em geral não devem animar: a pessoa quer velocidade.

## Easing (curvas)

- **Entrando ou saindo da tela: ease-out.** Começa rápido e desacelera, então parece responsivo.
- **Algo que já está na tela e muda de lugar: ease-in-out.**
- **Evite ease-in** em interface: começa devagar e passa sensação de atraso.
- **`linear` só para movimento contínuo**: marquee, spinner, barra de progresso, tracejado correndo.
- As curvas padrão do CSS são fracas. Prefira curvas próprias, mais marcadas:

```css
/* made by lydson */
:root{
  --ease-out: cubic-bezier(.23, 1, .32, 1);     /* entradas, hovers */
  --ease-in-out: cubic-bezier(.77, 0, .175, 1); /* objetos que viajam */
}
```

## Duração

- Interface deve ser rápida: a maioria das animações entre **150 e 300ms**.
- Hover e clique: ~150ms. Dropdown, tooltip: ~150–200ms. Modal, drawer: ~200–300ms.
- Acima de ~300ms numa interação comum, a interface começa a parecer lenta.
- Movimentos maiores (atravessar a tela) podem ser um pouco mais longos que movimentos pequenos.
- A saída pode ser mais rápida que a entrada.

## O que animar

- Anime só **`transform`** e **`opacity`** sempre que puder. Eles rodam na GPU e não fazem o navegador recalcular layout.
- Evite animar `width`, `height`, `top`, `left`, `margin`, `padding`: causam travadas.
- `filter: blur()` pequeno ajuda a disfarçar a troca entre dois estados (ex.: texto mudando), mas é caro em áreas grandes.
- `clip-path` é ótimo para revelar conteúdo, abas e efeitos de "preenchimento".

## Detalhes que fazem a diferença

- **Nunca anime a partir de `scale(0)`.** Nada no mundo real surge do nada. Comece em `scale(.95)` ou `.97` com `opacity: 0`.
- **Origem certa:** um popover ou dropdown deve crescer a partir do botão que o abriu (`transform-origin` no lado do gatilho), não do centro. Modais centralizados são a exceção.
- **Botão que responde:** `:active { transform: scale(.97) }` dá sensação de clique físico.
- **Hover só onde existe mouse:** envolva em `@media (hover: hover) and (pointer: fine)`, senão no celular o hover "gruda" depois do toque.
- **Tooltips:** um pequeno atraso no primeiro; depois que um abriu, os vizinhos abrem na hora e sem animação.
- **Escalonar (stagger):** listas e blocos que entram em sequência, com 30–80ms entre itens, parecem mais naturais que tudo de uma vez.
- **Toasts e notificações:** empilhe, deixe a pessoa passar o mouse para pausar o tempo, e permita arrastar para dispensar.
- **Drawers e gestos:** acompanhe o dedo de verdade; ao soltar, use a velocidade do gesto para decidir se fecha ou volta.

## Interrompível

- Animações que a pessoa pode interromper no meio (abrir e fechar rápido) devem usar **`transition`**, não `@keyframes`. A transition sai do ponto atual; o keyframe recomeça do zero e dá um "pulo".
- **Springs** (molas) são ótimas para gestos e para coisas que podem mudar de direção no meio: elas continuam do ponto e da velocidade em que estão.
- Mola sem quique exagerado na interface do dia a dia; quique só em momentos lúdicos.

## Acessibilidade

- Respeite `prefers-reduced-motion`, mas **reduzir não é zerar**: troque movimentos grandes por fades curtos e mantenha o que ajuda a entender o estado.
- Nunca deixe informação depender só de uma animação.
- Atenção: muitos computadores de empresa têm "efeitos de animação" desligados no sistema. Se o site desligar tudo nesse caso, vai parecer quebrado; prefira só encurtar.

## Como revisar uma animação

1. Ela tem motivo? Se não, remova.
2. Assista em **câmera lenta** (DevTools → Animations, velocidade 10% ou 25%). Erros de origem, curva e sobreposição aparecem na hora.
3. Teste no celular de verdade e com trackpad/mouse.
4. Use a interface várias vezes seguidas: o que era legal na primeira vez pode cansar na décima.
5. Interrompa no meio (clique duas vezes rápido, aperte Esc): precisa reverter suave.
6. Volte no dia seguinte com olhos frescos.

## Checklist

- [ ] Toda animação tem motivo; ações muito frequentes não animam
- [ ] ease-out para entrar/sair; ease-in-out para mover; nada de ease-in
- [ ] Duração entre 150 e 300ms na interface comum
- [ ] Só `transform` e `opacity` (salvo exceção pensada)
- [ ] Nada surge de `scale(0)`; popovers crescem do gatilho
- [ ] `:active` com `scale(.97)` em botões; hover só com mouse
- [ ] Interações interrompíveis usam transition ou spring
- [ ] `prefers-reduced-motion` reduz, não zera
- [ ] Revisado em câmera lenta e no celular

## Referências (fonte original)

- Site e artigos de Emil Kowalski: https://emilkowal.ski
- Curso de animação dele: https://animations.dev
- Skills oficiais dele para agentes de IA (emil-design-eng, review-animations): https://github.com/emilkowalski/skills
- Bibliotecas dele para estudar o código: Sonner (toasts) e Vaul (drawer), no GitHub.
