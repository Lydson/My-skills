<!-- made by lydson -->

# Skills de design para agentes de IA

Coleção de skills em Markdown para usar com Claude, Gemini, ChatGPT ou qualquer agente de IA que aceite instruções. Cada arquivo ensina o agente a produzir um tipo de material com bom acabamento visual: identidade de marca, planilhas, sites internos e animações.

São versões genéricas de skills que criei e uso no trabalho. Tirei os dados da empresa e mantive as regras, que servem para qualquer projeto.

## As skills

| Arquivo | Para que serve | Use quando |
|---|---|---|
| [`lydson-brand.md`](lydson-brand.md) | Modelo de identidade visual: paleta, tipografia, contraste, tokens CSS e regras de uso por formato | For criar qualquer material que precise seguir uma marca (site, slide, documento, gráfico, planilha) |
| [`lydson-sheets.md`](lydson-sheets.md) | Deixa planilhas do Google Sheets bonitas e consistentes: cabeçalho, faixas, fontes, formatos pt-BR, status coloridos e gráficos. Inclui um Apps Script pronto | For formatar uma planilha à mão ou com script |
| [`lydson-ultimate.md`](lydson-ultimate.md) | Cria sites internos para apresentar uma novidade: landing de lançamento + guia em etapas com questionário opcional, dark e light mode, movimento e publicação no Google Apps Script | For lançar um processo, ferramenta ou automação e precisar explicar como funciona |
| [`emil-animacoes.md`](emil-animacoes.md) | Princípios de animação de interface inspirados em Emil Kowalski: quando animar, curvas, duração, detalhes e revisão | For criar ou revisar animações em sites e componentes |

## Como elas se conectam

```
lydson-brand ──► lydson-sheets      (cores e fontes nas planilhas)
      │
      └────────► lydson-ultimate ◄── emil-animacoes   (cores + movimento nos sites)
```

- **lydson-brand** é a base: define cores e fontes. As outras usam a mesma paleta de exemplo.
- **lydson-sheets** aplica a marca nas planilhas.
- **lydson-ultimate** usa a marca e os princípios de **emil-animacoes** para os sites.

Para adaptar a uma marca real, troque a paleta e as fontes no `lydson-brand.md` e repita os mesmos hex nos outros arquivos.

## Como usar

**Claude (claude.ai ou Claude Code)**
Crie uma pasta com o nome da skill, salve o arquivo dentro dela como `SKILL.md` e envie como skill. O cabeçalho `name` / `description` no topo de cada arquivo já está no formato esperado.

```
lydson-brand/
└── SKILL.md
```

**Gemini, ChatGPT ou outro agente**
Cole o conteúdo do arquivo no início da conversa (ou nas instruções do Gem / GPT) e depois faça o pedido. Exemplo:

> Use a skill acima. Formate a aba "Base" desta planilha: colunas E e F são moeda, B é data e H é status.

**Google Apps Script**
As skills `lydson-sheets` e `lydson-ultimate` trazem código pronto. Abra a planilha em **Extensões → Apps Script**, cole o código e salve. Na planilha, recarregue a página para ver o menu.

## Estrutura de cada arquivo

1. Cabeçalho (`name` e `description`): diz ao agente quando usar.
2. Regras: o que fazer e o que evitar.
3. Exemplos de código (CSS, HTML, Apps Script) quando faz sentido.
4. Checklist final para conferir antes de entregar.

## Créditos

- Os princípios de animação são um resumo, com minhas palavras, das ideias de [Emil Kowalski](https://emilkowal.ski). Para a fonte original, veja o curso [animations.dev](https://animations.dev) e as [skills oficiais dele](https://github.com/emilkowalski/skills).
- Fontes sugeridas: [Fraunces](https://fonts.google.com/specimen/Fraunces) e [DM Sans](https://fonts.google.com/specimen/DM+Sans), do Google Fonts.

---

made by lydson · [GitHub](https://github.com/Lydson) · [LinkedIn](https://linkedin.com/in/lydson)
