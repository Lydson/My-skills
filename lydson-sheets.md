---
name: lydson-sheets
description: Deixa planilhas do Google Sheets com uma identidade visual consistente (cores, fontes, cabeçalho, faixas, formatos e status). Use ao formatar uma planilha à mão ou ao criar um Apps Script que formata abas.
---

<!-- made by lydson -->

# Planilhas bonitas e consistentes

Use sempre que for formatar uma planilha, à mão ou com Apps Script. O objetivo é planilha limpa, legível e com identidade: muito espaço, pouca cor, destaque só onde importa.

## Paleta

| Papel | Hex | Uso na planilha |
|---|---|---|
| Escuro (grafite) | `#1F2430` | Fundo do cabeçalho; texto de títulos |
| Fundo claro | `#FAFAF7` | Linhas ímpares; fundo geral |
| Verde-claro | `#ECF0EA` | Linhas pares (faixas) |
| Azul-claro | `#E6F2F8` | Células de destaque informativo, totais, notas |
| Destaque 1 (amarelo) | `#F2D35B` | Destaque pontual (um total, um KPI), **sempre com texto escuro** |
| Destaque 2 (violeta) | `#7A6CF0` | Títulos grandes, ícones, série principal de gráficos |
| Destaque 2 para texto pequeno | `#4B3FD0` | Links e palavras de destaque em tamanho normal |
| Texto secundário | `#4A5260` | Corpo da tabela |
| Legenda | `#5A6270` | Notas, rodapés, "atualizado em" |
| Borda | `#DDE1E6` | Bordas finas, quando precisar |

Status (sempre com texto, nunca só cor):

| Status | Fundo | Texto |
|---|---|---|
| OK / Concluído / Pago | `#DFF5EA` | `#1F7A4D` |
| Atenção / Pendente | `#FFF4D6` | `#8A5A00` |
| Erro / Divergente | `#FDE7E7` | `#B42318` |
| Em andamento | `#E7E9FE` | `#4B3FD0` |

## Regras de cor

1. **Uma cor de destaque por aba.** Destaque 1 OU destaque 2; o outro, se aparecer, é raro.
2. **Destaque é pontual**: uma célula, um total, um KPI. Nunca coluna ou aba inteira em cor de destaque.
3. **Destaque claro (amarelo) nunca como texto** e nunca com texto branco por cima. Só fundo, com texto `#1F2430`.
4. **Destaque 2 `#7A6CF0` como texto só em tamanho grande** (14pt+). Texto normal nessa cor usa `#4B3FD0`.
5. Cor nunca carrega sentido sozinha: o status também está escrito na célula.

## Fontes

- **Corpo e tabelas: DM Sans** (no Sheets: Fonte → Mais fontes → DM Sans). Alternativa: Arial.
- **Títulos de aba e KPIs: Fraunces** (Mais fontes). Se não aparecer, use Lora.
- No máximo 2 fontes por planilha.
- Tamanhos: título da aba 18–20pt; subtítulo 11pt cinza `#5A6270`; cabeçalho da tabela 10pt negrito; dados 10pt; KPI 24–28pt.

## Estrutura de uma aba

- **Cabeçalho da tabela**: fundo `#1F2430`, texto `#FAFAF7`, DM Sans negrito, alinhado ao centro na vertical, altura 32px, linha congelada.
- **Faixas alternadas**: `#FAFAF7` / `#ECF0EA`. Sem bordas grossas; se precisar, borda fina `#DDE1E6` só embaixo.
- **Linhas de grade ocultas** (Ver → Mostrar → Linhas de grade) em abas de resumo e dashboards. Em abas de base (dados brutos), pode manter.
- **Alinhamento**: texto à esquerda, números e valores à direita, datas e status ao centro.
- **Respiro**: altura de linha 24–28px; largura de coluna pelo conteúdo + folga; nada de texto cortado (use quebra de linha só em colunas de observação).
- **Aba de resumo / dashboard**: título em Fraunces na A1, subtítulo com "Atualizado em" na A2, uma linha em branco, depois os KPIs em blocos de células mescladas com fundo azul-claro `#E6F2F8` (o KPI principal pode ser no destaque 1 com texto escuro).
- **Cor das abas** (guia na parte de baixo): resumo em `#7A6CF0`, bases em `#1F2430`, auxiliares sem cor.

## Formatos de número (pt-BR)

- Moeda: `"R$" #,##0.00` (negativos em vermelho: `"R$" #,##0.00;[Red]-"R$" #,##0.00`)
- Percentual: `0.00%`
- Inteiro: `#,##0`
- Data: `dd/mm/yyyy`; data e hora: `dd/mm/yyyy hh:mm`
- CPF/CNPJ como texto, para não perder zeros à esquerda.
- A planilha deve estar com localidade **Brasil** (Arquivo → Configurações) para vírgula decimal e ponto de milhar.

## Status com lista suspensa

Colunas de status usam lista suspensa (Dados → Validação de dados → Lista suspensa) com as cores da tabela de status. Os mesmos nomes sempre: "Concluído", "Pendente", "Divergente", "Em andamento".

## Gráficos

- Série principal `#7A6CF0`; comparação `#1F2430` ou cinza `#A9B0BA`.
- Fundo do gráfico `#FAFAF7` ou transparente, sem bordas, título em DM Sans 12pt `#1F2430`.
- Rótulos de dados só no que importa; legenda embaixo.

## Apps Script pronto

Cole em Extensões → Apps Script, salve e rode `aplicarEstilo` com a aba desejada aberta. Ajuste as constantes do topo.

```javascript
// made by lydson
const MARCA = {
  escuro: '#1F2430', claro: '#FAFAF7', verdeClaro: '#ECF0EA', azulClaro: '#E6F2F8',
  destaque1: '#F2D35B', destaque2: '#7A6CF0', destaque2Texto: '#4B3FD0',
  texto2: '#4A5260', legenda: '#5A6270', borda: '#DDE1E6',
  fonte: 'DM Sans', fonteTitulo: 'Fraunces'
};

// Colunas por tipo (letras). Deixe vazio o que não existir.
const COLUNAS_MOEDA = [];       // ex.: ['E', 'F']
const COLUNAS_DATA = [];        // ex.: ['B']
const COLUNAS_PERCENTUAL = [];  // ex.: ['G']
const COLUNA_STATUS = '';       // ex.: 'H'

function onOpen() {
  SpreadsheetApp.getUi()
    .createMenu('✦ Estilo')
    .addItem('Aplicar estilo nesta aba', 'aplicarEstilo')
    .addToUi();
}

function aplicarEstilo() {
  const aba = SpreadsheetApp.getActiveSheet();
  const linhas = aba.getLastRow();
  const colunas = aba.getLastColumn();
  if (linhas === 0 || colunas === 0) return;

  const tudo = aba.getRange(1, 1, linhas, colunas);
  const cabecalho = aba.getRange(1, 1, 1, colunas);

  // Fonte e cor do texto
  tudo.setFontFamily(MARCA.fonte).setFontSize(10).setFontColor(MARCA.texto2)
      .setVerticalAlignment('middle');

  // Faixas alternadas + cabeçalho escuro
  tudo.getBandings().forEach(function (b) { b.remove(); });
  tudo.applyRowBanding()
    .setHeaderRowColor(MARCA.escuro)
    .setFirstRowColor(MARCA.claro)
    .setSecondRowColor(MARCA.verdeClaro);
  cabecalho.setFontColor(MARCA.claro).setFontWeight('bold').setWrap(true);
  aba.setRowHeight(1, 32);
  if (linhas > 1) aba.setRowHeights(2, linhas - 1, 26);
  aba.setFrozenRows(1);

  // Formatos
  formatar_(aba, linhas, COLUNAS_MOEDA, '"R$" #,##0.00;[Red]-"R$" #,##0.00', 'right');
  formatar_(aba, linhas, COLUNAS_PERCENTUAL, '0.00%', 'right');
  formatar_(aba, linhas, COLUNAS_DATA, 'dd/mm/yyyy', 'center');

  // Status com cores
  if (COLUNA_STATUS && linhas > 1) aplicarStatus_(aba, COLUNA_STATUS, linhas);

  aba.autoResizeColumns(1, colunas);
}

function formatar_(aba, linhas, letras, formato, alinhamento) {
  if (linhas < 2) return;
  letras.forEach(function (letra) {
    aba.getRange(letra + '2:' + letra + linhas)
      .setNumberFormat(formato).setHorizontalAlignment(alinhamento);
  });
}

function aplicarStatus_(aba, letra, linhas) {
  const faixa = aba.getRange(letra + '2:' + letra + linhas);
  const status = [
    ['Concluído', '#DFF5EA', '#1F7A4D'],
    ['Pendente', '#FFF4D6', '#8A5A00'],
    ['Divergente', '#FDE7E7', '#B42318'],
    ['Em andamento', '#E7E9FE', '#4B3FD0']
  ];
  faixa.setDataValidation(SpreadsheetApp.newDataValidation()
    .requireValueInList(status.map(function (s) { return s[0]; }), true)
    .setAllowInvalid(true).build());
  faixa.setHorizontalAlignment('center').setFontWeight('bold');

  const outras = aba.getConditionalFormatRules().filter(function (r) {
    return !r.getRanges().some(function (rg) { return rg.getA1Notation() === faixa.getA1Notation(); });
  });
  const novas = status.map(function (s) {
    return SpreadsheetApp.newConditionalFormatRule()
      .whenTextEqualTo(s[0]).setBackground(s[1]).setFontColor(s[2])
      .setRanges([faixa]).build();
  });
  aba.setConditionalFormatRules(outras.concat(novas));
}
```

## Checklist

- [ ] Cabeçalho escuro com texto claro, linha 1 congelada
- [ ] Faixas `#FAFAF7` / `#ECF0EA`, sem bordas grossas
- [ ] DM Sans no corpo; Fraunces só em títulos e KPIs
- [ ] Uma cor de destaque por aba; destaque claro nunca como texto
- [ ] Moeda, data e percentual no formato pt-BR, alinhados certo
- [ ] Status escrito na célula, com cor de apoio
- [ ] Nenhum texto cortado; colunas com folga
- [ ] `made by lydson` no topo de todo script
