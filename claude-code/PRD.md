# PRD — Financeiro Família Carvalho da Costa
**Versão:** 1.2 — Aguardando aprovação  
**Autor:** Discovery com Josias & Carol  
**Data:** Junho 2026  
**Status:** 🟡 Em revisão

---

## 1. Contexto e Problema

Josias e Carol gerenciam as finanças familiares com contribuições mensais fixas (Josias: R$ 2.000 / Carol: R$ 1.500) e um orçamento compartilhado. O controle atual é feito em uma planilha Google Sheets mantida exclusivamente por Josias, o que gera dois problemas centrais:

- **Josias acumula lançamentos** e só atualiza no fim do mês, porque a planilha é difícil de usar no celular.
- **Carol não tem visibilidade** das finanças familiares e se sente perdida sobre contas, parcelas e saldo disponível.

A solução precisa resolver os dois lados: facilitar o lançamento para Josias (e eventualmente Carol) e dar autonomia de visualização para Carol.

---

## 2. Solução Proposta

Um **web app single-page** (HTML + JavaScript puro, sem dependências de servidor) com duas seções principais:

- **Nova Entrada** — formulário rápido, otimizado para celular, para lançar despesas
- **Dashboard** — painel analítico com todos os dados em formato visual

O app usa **Google Apps Script** como backend gratuito, gravando e lendo os dados diretamente na planilha Google Sheets existente. A URL gerada pelo Apps Script pode ser acessada pelo celular de ambos, sem instalar nada.

---

## 3. Arquitetura Técnica

```
Celular (Josias ou Carol)
        ↓ abre URL
Web App (HTML/JS hospedado no Google Apps Script)
        ↓ fetch POST/GET
Google Apps Script (doPost / doGet)
        ↓ SpreadsheetApp
Google Sheets (planilha existente — aba "Base")
```

- **Frontend:** HTML + CSS + JS em arquivo único (`Index.html` no Apps Script)
- **Backend:** `Code.gs` no Google Apps Script (gratuito, sem servidor)
- **Banco de dados:** Aba `Base` da planilha existente (sem quebrar o histórico)
- **Autenticação:** URL com token secreto no parâmetro (sem login formal — segurança por obscuridade da URL)

---

## 4. Funcionalidades

### 4.1 Modo Nova Entrada

**Objetivo:** permitir lançar uma despesa em menos de 15 segundos no celular.

| Campo | Tipo | Detalhe |
|---|---|---|
| Nome da despesa | Lista suspensa + campo livre | Ver regras abaixo |
| Valor | Numérico (R$) | Teclado numérico no mobile. Sempre gravado em reais na planilha |
| Categoria | Seleção | Lista fixa: Moradia, Compra, Veículo, Viagem, Saúde, Alimentação, Lazer, Outros |
| Responsável | Seleção | Família / Josias / Carol |
| Tipo | Toggle | À vista / Parcelado |
| Mês/Ano | Seleção | Padrão: mês atual. Permite lançar em meses anteriores |

#### Regras do campo "Nome da despesa"

A lista suspensa apresenta os nomes fixos mais comuns:

> Aluguel · Internet · Água · Luz · Entrada Jóquei · Evolução Obra Jóquei · **Outros...**

Se o usuário selecionar **"Outros..."**, um campo de texto livre aparece logo abaixo para digitação manual.

#### Regras para despesas Parceladas

Quando o toggle **"Parcelado"** é ativado, o fluxo muda:

**Passo 1 — Verificar parcelamentos ativos**
Antes de qualquer campo novo, o app consulta a planilha e exibe os parcelamentos ainda em andamento com parcelas em aberto. Atualmente os parcelamentos ativos são:

| Nome | Progresso atual | Término previsto |
|---|---|---|
| Entrada Jóquei | 20/36 (Jun/2026) | Nov/2027 |
| Evolução Obra Jóquei | 14/36 (Jun/2026) | Abr/2028 |

Para cada parcelamento ativo, o app mostra quais meses/anos ainda estão sem valor preenchido na planilha (linhas com valor em branco). O usuário seleciona o mês que quer preencher e informa o valor — o app grava exatamente naquela linha já existente, sem criar uma nova.

**Passo 2 — Criar novo parcelamento**
Se nenhum dos parcelamentos ativos se aplica, o usuário pode criar um novo. Campos adicionais que aparecem:

| Campo | Tipo | Detalhe |
|---|---|---|
| Total de parcelas | Numérico | Ex: 12 |
| Número da primeira parcela | Numérico | Padrão: 1 |

O Apps Script gera automaticamente todas as linhas futuras na aba `Base`, respeitando o padrão da planilha:
- **Nome:** `"[Nome] N/Total"` — ex: `"Mercado 1/12"`, `"Mercado 2/12"` ... `"Mercado 12/12"`
- **Coluna Parcelas:** número total (ex: `12`)
- **Coluna Parcela atual:** número sequencial (ex: `1`, `2` ... `12`)
- **Coluna Parcelamento:** fórmula `=CONCATENATE(I_linha,"/",H_linha)` — exatamente como já existe na planilha
- **Coluna Datejust:** fórmula `=DATE(A_linha,MONTH(1&B_linha),1)` — exatamente como já existe na planilha
- Linhas futuras são criadas com valor em branco (a ser preenchido mês a mês, conforme fluxo do Passo 1)

**Comportamento geral:**
- Ao confirmar, o app envia os dados para o Apps Script, que grava na aba `Base`
- Valores sempre gravados como número puro em reais (sem símbolo R$ na célula, seguindo o padrão da planilha)
- Feedback visual de sucesso/erro após o envio
- Botão "Limpar" para resetar o formulário

---

### 4.2 Modo Dashboard

**Objetivo:** dar visibilidade completa das finanças para Josias e Carol, sem precisar abrir a planilha.

#### Bloco 1 — Resumo do Mês Atual
- Total gasto no mês (soma de todas as despesas)
- ~~Total por responsável (Família / Josias / Carol)~~ — **removido na v1.4** (ver seção 10.4): simplificado porque Carol vem lançando pouco no app, tornando esse detalhamento pouco útil no dia a dia
- Contribuição total (R$ 3.500 fixo)
- **Saldo do mês** (contribuição menos gastos) — destaque visual: verde se positivo, vermelho se negativo
- **Comparação com o mês anterior** (v1.4, seção 10.4) — diferença do total gasto vs. mês anterior, vermelho se gastou mais, verde se gastou menos
- Seletor de mês/ano para navegar entre meses passados

#### Bloco 2 — Gastos por Categoria (mês selecionado)
- Gráfico de barras horizontais ou pizza mostrando o valor por categoria
- Ranking das categorias do maior para o menor gasto
- Percentual de cada categoria sobre o total

#### Bloco 3 — Parcelamentos Ativos
- Lista de todos os parcelamentos em andamento
- Para cada um: nome, valor da parcela, parcela atual/total, mês de término
- Indicador visual de progresso (ex: barra "13/36")
- Valor total comprometido em parcelamentos no mês atual

#### Bloco 4 — Histórico Mensal (linha do tempo)
- Gráfico de linha ou barras com o total gasto por mês nos últimos 12 meses
- Linha de referência mostrando a contribuição mensal (R$ 3.500)
- Permite identificar meses fora do padrão

#### Bloco 5 — Visão Futura (próximos 6 meses)
- Projeção dos gastos já conhecidos (parcelamentos futuros já na planilha)
- Mostra o comprometimento mínimo de cada mês futuro com base nos parcelamentos ativos

---

## 5. Dados Existentes e Regras da Planilha

O histórico da planilha será preservado e utilizado no Dashboard desde o início.

- **Período:** Dezembro/2022 até mês atual (dados reais) + projeções de parcelamentos até Abril/2028
- **Volume:** ~280 linhas na aba Base
- **Parcelamentos ativos em Jun/2026:** apenas Entrada Jóquei (20/36) e Evolução Obra Jóquei (14/36). Todos os demais parcelamentos históricos já foram quitados (Carro Pneu, Tv, Tablet, S23 Carol, Sinal Jóquei etc.)
- **Linhas de parcelamentos futuros já existem na planilha** com valor em branco — o app deve preencher essas linhas, não criar novas

### 5.1 Regra da coluna Datejust (coluna C)

A coluna `Datejust` é uma **data calculada** a partir do Ano (coluna A) e do Mês (coluna B):

```
=DATA(A2;MÊS(1&B2);1)
→ Converte Ano + nome do mês em texto (ex: "Dezembro") para uma data real (ex: 01/12/2022)
```

**Por que essa fórmula existe — propósito de design:**

Josias utiliza o padrão de **pré-criar linhas futuras em lote** para despesas de longo prazo. O fluxo é:

1. Replica a linha da despesa N vezes no final da tabela, uma para cada mês futuro, já com Ano, Mês, Categoria, Nome, Tipo, Parcelas e Parcelamento preenchidos — mas **Valor em branco**
2. A fórmula `Datejust` já calcula a data correta de cada linha automaticamente
3. Quando quiser reorganizar cronologicamente, Josias **ordena a tabela pelo campo `Datejust` com um clique**, e todas as linhas se encaixam no lugar certo
4. Mês a mês, vai preenchendo apenas o campo Valor nas linhas que chegam

**Exemplo real:** a coluna `Água` não existia na planilha original. Josias criou as linhas de Dezembro/2025 até Abril/2028 de uma vez, todas com valor em branco, e depois ordenou pela `Datejust`. As linhas futuras já estão posicionadas corretamente na tabela, aguardando preenchimento mensal.

**Implicação para o app:**

O Apps Script deve replicar exatamente esse comportamento ao criar um novo parcelamento:
- Gravar a fórmula `=DATE(A{n},MONTH(1&B{n}),1)` na coluna C de cada linha gerada (sintaxe em inglês, pois Apps Script usa locale EN)
- Gravar a fórmula `=CONCATENATE(I{n},"/",H{n})` na coluna J (Parcelamento) de cada linha
- O valor (coluna F) das parcelas futuras fica **em branco** — apenas a primeira parcela leva o valor informado pelo usuário
- Após inserir todas as linhas, o Apps Script deve **re-ordenar a aba Base pela coluna C (Datejust) em ordem crescente** automaticamente, dispensando o passo manual de Josias

---

## 6. Design e Experiência

- **Interface mobile-first:** botões grandes, campos com teclado correto (numérico para valores)
- **Duas abas fixas** na parte inferior da tela: "Nova Entrada" e "Dashboard"
- **Cores:** esquema discreto, sem poluição visual — fundo claro, destaques em verde (positivo) e vermelho (negativo)
- **Sem login:** a URL já é o acesso. Josias compartilha a URL com Carol via WhatsApp
- **Sem instalação:** abre direto no navegador do celular como qualquer site

---

## 7. Fora do Escopo (v1)

Os itens abaixo foram identificados mas não fazem parte da primeira versão:

- Controle de receitas / salários
- Metas de economia
- Notificações ou alertas automáticos
- Múltiplos usuários com login separado
- Lançamento de despesas recorrentes automáticas (fixas mensais)
- Edição ou exclusão de lançamentos já feitos via app (por ora, direto na planilha)

---

## 8. Setup Manual (o que Josias precisará fazer uma vez)

1. Abrir a planilha Google Sheets
2. Ir em **Extensões → Apps Script**
3. Criar dois arquivos: `Code.gs` (backend) e `Index.html` (frontend) — ambos fornecidos prontos
4. Clicar em **Implantar → Nova implantação → Aplicativo web**
5. Configurar acesso: "Qualquer pessoa" (para que Carol também acesse)
6. Copiar a URL gerada e compartilhar com Carol

Tempo estimado de setup: **10–15 minutos**.

---

## 9. Critérios de Aceitação

O app estará pronto quando:

- [ ] É possível lançar uma despesa à vista em menos de 15 segundos no celular
- [ ] É possível lançar uma despesa parcelada e as parcelas futuras são geradas automaticamente na planilha
- [ ] O Dashboard mostra corretamente o resumo do mês atual com saldo
- [ ] O gráfico de categorias reflete os dados reais da planilha
- [ ] Os parcelamentos ativos são listados com progresso e data de término
- [ ] O histórico dos últimos 12 meses aparece no gráfico de linha
- [ ] Carol consegue acessar e entender o Dashboard sem ajuda de Josias
- [ ] O app funciona no celular (iOS e Android) sem instalação

---

## 10. Melhorias v1.3 — Drill-down de Categorias e Histórico por Despesa (Set/2026)

**Status:** ✅ Aprovado por Josias em 19/09/2026 — Frontend apenas, sem alteração no backend/contrato de API.

### 10.1 História — Detalhar despesas de uma categoria

> Como Josias/Carol, quero clicar em uma categoria na aba Categorias (ex: Apartamento ou Moradia) e ver a lista das despesas específicas que compõem aquele total no mês selecionado, para entender o que gerou o gasto sem abrir a planilha.

**Critérios de aceitação:**
- Clicar/tocar num item da legenda de categoria abre a lista de despesas daquela categoria, no mês/ano selecionado
- Cada item mostra nome, responsável, valor e parcela (se houver)
- A soma da lista bate com o valor total da categoria
- Funciona pra qualquer categoria (não só Moradia/Apartamento)

### 10.2 História — Histórico mês a mês de uma despesa específica

> Como Josias/Carol, quero ver o histórico mês a mês de uma despesa específica (ex: "Luz"), e não só o total da categoria, para acompanhar a evolução de uma conta recorrente.

**Critérios de aceitação:**
- Dá pra visualizar os últimos 12 meses (mesmo estilo visual do histórico geral) com o valor pago daquela despesa específica em cada mês
- Meses sem lançamento daquela despesa aparecem como zero, sem quebrar o gráfico
- Fica claro no título qual despesa está sendo mostrada (ex: "Histórico — Luz")
- **Abaixo do gráfico de barras, uma tabela lista cada mês com o valor exato pago** — necessário porque despesas que evoluem aos poucos (ex: Entrada Jóquei) ficam difíceis de ler só pela altura da barra
- **Coluna de variação:** cada linha da tabela mostra também a diferença de valor em relação ao mês anterior — vermelho quando o valor subiu (acréscimo), verde quando caiu (decréscimo). O primeiro mês do período não tem comparação (sem variação exibida)
- **Indicação de período e histórico completo:** por padrão mostra os últimos 12 meses, com um texto deixando isso explícito. Um botão "Ver histórico completo" recarrega o gráfico e a tabela desde o primeiro mês em que aquela despesa específica foi lançada (não desde o início dos dados do app, caso a despesa seja mais recente) até o mês atualmente selecionado. Funciona para qualquer despesa. Dá pra voltar à visão de 12 meses
- **Gráfico com muitos meses (histórico completo):** quando o número de meses excede o que cabe confortavelmente no componente, o gráfico de barras vira uma faixa com rolagem horizontal (slide), em vez de espremer todas as barras e ficar ilegível. A tabela abaixo continua listando todos os meses normalmente (com scroll vertical da página)
- **Regra de agrupamento de parcelados:** despesas parceladas são salvas como `"Nome N/Total"` (ex: `"Mercado 3/12"`). O histórico por despesa agrupa todas as parcelas pelo nome base (sem o sufixo `N/Total`), mostrando uma única linha do tempo (ex: parcela 1 em Jan, parcela 2 em Fev, ...)

### 10.3 História — Ir do Resumo direto pro histórico da despesa

> Como Josias/Carol, quero clicar numa despesa listada no Resumo do mês e ir direto pro histórico mês a mês dela (história 10.2), sem precisar procurar manualmente.

**Critérios de aceitação:**
- Cada despesa listada em "Despesas do mês" no Resumo é clicável
- Ao clicar, abre a aba Histórico já mostrando o histórico daquela despesa (aplicando a mesma regra de agrupamento por nome base da história 10.2)
- Fácil de voltar pro Resumo depois de ver o histórico

### 10.4 História — Simplificar o card de saldo do mês e comparar com o mês anterior

**Status:** ✅ Aprovado por Josias em 19/09/2026.

> Como Josias, quero que o card de resumo do mês mostre só o essencial (total gasto e contribuição), sem os totais por Família/Carol que hoje pouco refletem a realidade (Carol vem lançando pouco), e quero ver se estou gastando mais ou menos que o mês passado, pra ter uma noção rápida de tendência sem precisar comparar manualmente.

**Critérios de aceitação:**
- O card de saldo do mês remove os itens "Família" e "Carol" (mantém Total gasto, Contribuição e o Saldo com sinal/cor que já existem)
- Novo item mostra a diferença entre o total gasto neste mês e o total gasto no mês anterior, com indicador visual — vermelho quando gastou mais, verde quando gastou menos (mesma convenção já usada no histórico por despesa, seção 10.2)
- Se não houver dado do mês anterior (ex: primeiro mês de uso do app), o item some ou mostra estado vazio, sem quebrar a tela
- O resumo continua carregando normalmente mesmo enquanto a comparação com o mês anterior ainda está sendo buscada em segundo plano

### 10.5 História — Detalhar despesas de uma categoria a partir do Histórico mensal

**Status:** ✅ Aprovado por Josias em 20/09/2026.

> Como Josias/Carol, quero que ao clicar num mês no gráfico de Histórico e ver o detalhamento por categoria, eu possa clicar numa categoria (ex: Apartamento, Moradia) pra ver as despesas daquele mês naquela categoria — e a partir daí, clicar numa despesa pra ver o histórico dela (mesmo comportamento já existente no Resumo e na aba Categorias).

**Critérios de aceitação:**
- Ao detalhar um mês no Histórico (clique na barra), cada categoria listada é clicável e abre a lista de despesas daquele mês/categoria
- Cada despesa dessa lista é clicável e leva pro histórico mês a mês dela (mesmo comportamento já existente na história 10.3)
- Mesmo padrão visual já usado no drill-down de categoria da história 10.1

### 10.6 História — Total no período no histórico de uma despesa

**Status:** ✅ Aprovado por Josias em 20/09/2026.

> Como Josias/Carol, ao ver o histórico de uma despesa específica (ex: Aluguel), quero ver o valor total gasto naquela despesa no período mostrado (últimos 12 meses ou histórico completo), pra saber o total acumulado sem precisar somar manualmente.

**Critérios de aceitação:**
- O total do período é exibido de forma destacada, próximo ao aviso de período (12 meses / completo)
- O total se recalcula corretamente ao alternar entre "últimos 12 meses" e "histórico completo"

### 10.7 História — Histórico mês a mês de uma categoria inteira

**Status:** ✅ Aprovado por Josias em 20/09/2026.

> Como Josias/Carol, ao ver as despesas de uma categoria (seja na aba Categorias ou no drill-down de um mês no Histórico), quero também poder ver o histórico mês a mês do total gasto naquela categoria (ex: "quanto venho gastando com Apartamento por mês"), não só o detalhe de um mês específico.

**Critérios de aceitação:**
- Na lista de despesas de uma categoria (em qualquer lugar que ela apareça — Categorias ou Histórico), tem um botão "Ver histórico de [categoria]"
- Esse histórico usa o mesmo padrão já existente na história 10.2/10.6 (gráfico + tabela com variação + total no período + botão de histórico completo), mas somando todas as despesas da categoria em vez de uma despesa específica

---

*Este documento está sujeito à aprovação de Josias antes do início do desenvolvimento.*
