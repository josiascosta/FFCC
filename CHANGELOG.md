# Changelog — FFCC (Financeiro Família Carvalho da Costa)

Todas as mudanças notáveis do app são documentadas aqui. Cada entrada explica não só o que mudou, mas por quê — qual problema real estava incomodando e como a mudança resolve.

O formato segue [Keep a Changelog](https://keepachangelog.com/pt-BR/1.0.0/), adaptado.

---

## [Não lançado]

_Nada pendente no momento._

## [1.5] - 2026-09-20

### Adicionado

- **Drill-down de categoria a partir do Histórico mensal.** Ao clicar num mês no gráfico de Histórico e ver o detalhamento por categoria, agora dá pra clicar numa categoria (ex: Apartamento, Moradia) e ver as despesas daquele mês naquela categoria — e a partir daí, clicar numa despesa pra ver o histórico dela. Mesmo comportamento que já existia na aba Categorias e no Resumo, agora também disponível aqui.
  **Problema que resolve:** o detalhamento de um mês no Histórico só mostrava o total por categoria, sem forma de saber quais despesas específicas compunham aquele valor naquele mês, nem de navegar daí pro histórico de uma despesa.

- **Total no período no histórico de uma despesa.** Ao ver o histórico de uma despesa específica (ex: Aluguel), agora aparece o valor total gasto naquela despesa no período mostrado (últimos 12 meses ou histórico completo), ao lado do aviso de período.
  **Problema que resolve:** não dava pra saber o total acumulado de uma despesa ao longo do tempo sem somar os valores manualmente na tabela.

- **Histórico mês a mês de uma categoria inteira.** Em qualquer lugar que a lista de despesas de uma categoria apareça (aba Categorias ou drill-down do Histórico), agora tem um botão "Ver histórico de [categoria]" que mostra a evolução mês a mês do total gasto naquela categoria inteira — com o mesmo padrão já usado no histórico por despesa (gráfico, tabela com variação, total do período, histórico completo).
  **Problema que resolve:** só dava pra ver o histórico de uma despesa isolada (ex: Luz) ou o total de uma categoria num único mês — não havia como acompanhar a tendência de uma categoria completa (ex: "quanto venho gastando com Apartamento por mês") ao longo do tempo.

---

## [1.4] - 2026-09-19

### Adicionado

- **Detalhamento de despesas por categoria (drill-down).** Na aba Categorias, clicar em qualquer item da legenda (ex: "Apartamento", "Moradia") agora abre a lista das despesas específicas que compõem aquele total, no mês selecionado — com nome, responsável, valor e parcela quando houver.
  **Problema que resolve:** o gráfico de pizza só mostrava o total por categoria. Pra saber *o que exatamente* formava aquele valor (ex: quais contas caem em "Apartamento"), era preciso abrir a planilha do Google Sheets manualmente.

- **Histórico mês a mês de uma despesa específica.** Agora dá pra ver a evolução de uma despesa isolada (ex: "Luz", "Entrada Jóquei") ao longo do tempo — não só o total da categoria à qual ela pertence. Despesas parceladas (salvas como `"Nome N/Total"`, ex: `"Mercado 3/12"`) são agrupadas automaticamente pelo nome base, exibindo uma linha do tempo única do parcelamento inteiro.
  **Problema que resolve:** o histórico geral (aba Histórico) só mostrava o total gasto no mês inteiro. Não havia como acompanhar isoladamente uma conta recorrente (tipo "quanto venho pagando de Luz mês a mês") nem visualizar a evolução de um parcelamento específico (ex: Entrada Jóquei) por conta própria.

- **Navegação direta do Resumo para o histórico de uma despesa.** Na aba Resumo, clicar em qualquer despesa listada em "Despesas do mês" leva direto para o histórico mês a mês daquela despesa (reaproveitando a funcionalidade acima), com um botão "← Voltar ao histórico geral" para retornar.
  **Problema que resolve:** sem esse atalho, o usuário precisaria sair do Resumo, ir manualmente até Categorias, achar a categoria certa e então localizar a despesa — um caminho longo pra uma pergunta simples ("quanto tá evoluindo essa conta que acabei de ver aqui?").

- **Tabela de valores mês a mês com coluna de variação**, complementando o gráfico de barras do histórico por despesa. Cada linha mostra o valor exato do mês e a diferença em relação ao mês anterior, com indicador visual: **▲ vermelho** quando o valor subiu, **▼ verde** quando caiu. O primeiro mês do período não tem comparação.
  **Problema que resolve:** o gráfico de barras sozinho não deixava claro o valor exato de cada mês, e variações pequenas (ex: um parcelamento como "Evolução Obra Jóquei" que sobe aos poucos) ficavam visualmente imperceptíveis na altura da barra — a diferença de 1-2% de altura não se enxerga a olho nu, mesmo sendo uma mudança real.

- **Botão "Ver histórico completo" no histórico por despesa.** Por padrão a visualização mostra os últimos 12 meses (com aviso explícito disso na tela). Um botão permite carregar o histórico inteiro daquela despesa, desde o primeiro mês em que ela foi lançada (não desde o início dos dados do app, caso a despesa seja mais recente) até o mês atual, com opção de voltar para a visão de 12 meses.
  **Problema que resolve:** parcelamentos longos (ex: Entrada Jóquei, 36 parcelas) e despesas antigas têm uma história maior que 12 meses, mas o usuário só via a janela mais recente — sem forma de conferir a trajetória completa desde o início.

- **Rolagem horizontal (slide) no gráfico quando o histórico completo tem muitos meses.** Quando o período ultrapassa 12 meses, o gráfico de barras deixa de tentar espremer todas as colunas no mesmo espaço (o que deixava as barras ilegíveis) e passa a ser uma faixa com scroll horizontal, abrindo já posicionada no mês mais recente. A tabela abaixo continua listando todos os meses normalmente.
  **Problema que resolve:** ao abrir o histórico completo de parcelamentos longos como "Evolução Obra Jóquei" (36+ meses), o gráfico quebrava visualmente — barras finas demais para serem lidas, competindo por um espaço fixo pequeno demais pra tantos meses.

- **Comparação com o mês anterior no card de saldo do Resumo.** O card principal do Resumo agora mostra, além do total gasto e da contribuição, a diferença entre o total gasto neste mês e no mês anterior — **▲ vermelho** se gastou mais, **▼ verde** se gastou menos. Essa comparação carrega em segundo plano, sem travar o carregamento do resto do resumo.
  **Problema que resolve:** não havia como saber, de forma rápida, se o mês estava pior ou melhor que o anterior sem abrir o histórico e comparar manualmente.

### Removido

- **Totais por "Família" e "Carol" no card de saldo do mês.** O card de resumo mostrava o total gasto separado por "Família" e por "Carol", mas manteve isso simples agora, mostrando só Total gasto + Contribuição + Saldo + comparação com o mês anterior.
  **Motivo:** Carol vem lançando pouco no app ultimamente, então esse detalhamento estava mostrando números que não refletiam mais o uso real — a informação perdeu utilidade prática no dia a dia.

---

## Como uma nova versão é lançada

Este projeto é um app pessoal com deploy simples via GitHub Pages (`josiascosta.github.io/FFCC`) — cada `git push` para `main` atualiza o site ao vivo. O fluxo de trabalho completo (história de usuário → PRD → código → teste local → changelog → commit) está documentado em [`claude-code/MEMORIA.md`](./claude-code/MEMORIA.md).
