<!-- PADRAO-LISA -->
<p align="center">
  <img src="../../imagens/banner-lisa.png" alt="Lisa Logística Integrada Sulamericana — Documentação de Sistemas" width="100%">
</p>

<h1 align="center">Análise de Saldos – Estoque</h1>
<p align="center"><b>WMS</b> · Lisa Logística Integrada Sulamericana</p>

[⬅ Voltar ao índice](../../README.md)

---

## Sumário

- [1. Objetivo](#1-objetivo)
- [2. Antes de começar](#2-antes-de-começar)
- [3. Tela principal](#3-tela-principal)
- [4. Cabeçalho – campo a campo](#4-cabeçalho--campo-a-campo)
  - [4.1 Período](#41-período)
  - [4.2 Produto que não controla lote](#42-produto-que-não-controla-lote)
- [5. Processar a consulta](#5-processar-a-consulta)
  - [5.1 Aviso de fechamento atrasado](#51-aviso-de-fechamento-atrasado)
  - [5.2 Processamento](#52-processamento)
  - [5.3 Produto não cadastrado](#53-produto-não-cadastrado)
- [6. Pasta Saldo](#6-pasta-saldo)
- [7. Pastas de detalhe](#7-pastas-de-detalhe)
- [8. Pastas Kardex](#8-pastas-kardex)
- [9. Pasta Movimentos](#9-pasta-movimentos)
- [10. Pasta Poder Terc.](#10-pasta-poder-terc)
- [11. Pasta End. Visitados](#11-pasta-end-visitados)
  - [11.1 Como ler](#111-como-ler)
  - [11.2 Exemplo: pallet perdido](#112-exemplo-pallet-perdido)
- [12. Sequência de Abastecimento](#12-sequência-de-abastecimento)
- [13. Exportar para o Excel](#13-exportar-para-o-excel)
- [14. Filtrar Período](#14-filtrar-período)
- [15. Divergência – o que fazer](#15-divergência--o-que-fazer)
- [16. Perguntas frequentes](#16-perguntas-frequentes)
- [17. Perfil administrador](#17-perfil-administrador)
- [18. Resumo das Regras](#18-resumo-das-regras)
- [19. Histórico de versões](#19-histórico-de-versões)

---

## 1. Objetivo

A rotina **Análise de Saldos** (`U_ANALISE`) junta em uma única tela tudo o que aconteceu com o estoque de **um produto em um armazém**: o saldo do último fechamento, as entradas e saídas, os lotes, os endereços, quem fez cada movimentação e se os números estão batendo.

Ela substitui as consultas pelos **Genéricos**, que leem a tabela inteira e deixam o Protheus lento. Aqui a busca é feita só para o produto e o armazém informados.

**Fonte:** `ANALISE.PRW`

**Acesso:** Protheus › Módulo WMS › Personalizados › **Análise de Saldos**.

**Tabelas:** `SB1`, `SB2`, `SB5`, `SB6`, `SB8`, `SB9`, `SBF`, `SBJ`, `SBK`, `SBM`, `SA7`, `SD1`, `SD2`, `SD3`, `SD5`, `SDA`, `SDB`, `SF4`, `DC3` e `DC8`.

| Perfil | O que acessa |
|---|---|
| Usuário comum | **Modo consulta**: todas as pastas, filtros, pesquisa, Visualizar, Seq. Abastecimento e Excel. **Não altera nada** na base. |
| Administrador (grupo `000000`) | Rotina completa: as mesmas pastas, mais os botões de ajuste e o botão **Parâmetros** (seção 17). |

Este documento descreve o **modo consulta**.

### Palavras usadas neste manual

| Palavra | Significado |
|---|---|
| Armazém (Local) | Depósito onde o produto está (ex.: `60`). Cada armazém tem o seu saldo. |
| Endereço | Posição física onde a mercadoria fica (ex.: `2519101`, `DS60`). |
| Lote | Identificação de uma remessa do produto (ex.: `AUTO130411`). Só existe em produto que controla lote. |
| Fechamento | Foto do estoque tirada no fim do período pelo pessoal do estoque. É o ponto de partida da análise. |
| Kardex | Histórico de entradas e saídas em ordem de data, com o saldo depois de cada movimento. |
| NF Entrada / NF Saída | Entrada e saída por nota fiscal (`SD1` / `SD2`). |
| Mov. Interno | Movimento sem nota: requisição, devolução, transferência, acerto (`SD3`). |
| Mov. Lote | Movimento que altera o saldo de um lote (`SD5`). |
| Mov. WMS | Movimento de endereço: endereçamento, separação, transferência (`SDB`). |
| A Endereçar | Mercadoria que entrou e ainda não foi guardada em endereço (`SDA`). |
| Empenho | Quantidade reservada para um pedido ou separação. |
| TM / TES | Tipo do movimento: até **500** é **entrada**, acima de **500** é **saída**. Códigos `DE`, `PR` e `MA` também são entradas. |
| CF | Código fiscal. Em transferências: **RE4** = saída da origem, **DE4** = entrada no destino. |
| Num.Seq. | Número que amarra todas as partes de um movimento (nota ou movimento interno, lote e endereço). |

> Os nomes de botões e campos aparecem **exatamente como estão na tela**. No modo consulta, os códigos das tabelas são trocados por nomes fáceis (ex.: `SDB` = **Mov. WMS**, `SD3` = **Mov. Interno**).

---

## 2. Antes de começar

> ⚠️ **Importante:** para o usuário comum a tela é **somente consulta**. Pode clicar, filtrar e exportar à vontade: nada é gravado. Os botões que alteram a base não aparecem.

> 💡 **Dica:** a tela é alta. Se o rodapé ficar cortado no monitor, reduza o zoom do navegador (**Ctrl** e **-** uma vez, 90%).

---

## 3. Tela principal

Os números em vermelho identificam cada item da tela. Nas tabelas, a coluna **Nº** indica o número correspondente.

<p align="center">
  <img src="imagens/01-tela-inicial.png" alt="Tela principal antes de informar o produto"><br>
  <sub><b>Figura 1</b> — Tela principal antes de informar o produto</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Quadro Produto** | Produto, armazém, data Limite e dados do cadastro do produto (seção 4). |
| 2 | **Quadro Período** | Último Fechamento, Data Inicial e Data Final. Calculados pela rotina. |
| 3 | **Botões** | **Processar**, **Excel**, **Seq. Abastec.** e **Sair**. |
| 4 | **Linha do cliente** | Cliente, Grupo, EAN e Cód. Clac do produto. |
| 5 | **Pastas** | Cada pasta mostra uma parte do estoque. |
| 6 | **Setas** | Mostram as pastas que não cabem na largura (Kardex Lote, Kardex End., Movimentos, Poder Terc., End. Visitados). |
| 7 | **Área da pasta** | Conteúdo da pasta aberta. Ao abrir, aparece a pasta **Saldo**. |
| 8 | **Modo consulta** | Aviso de que a tela está somente para leitura. |

| Pasta | O que mostra | Seção |
|---|---|---|
| **Saldo** | Resumo: fechamento, saldo calculado, saldo atual e status OK/DIVERGÊNCIA. | 6 |
| **Lote x Mov.** | Saldo de cada lote e os movimentos do lote. | 7.1 |
| **End. x WMS** | Saldo de cada endereço e os movimentos do WMS, com usuário. | 7.2 |
| **Lote x End.** | Saldo do lote comparado com a soma dos endereços. | 7.3 |
| **Fechamentos** | Fechamento por lote comparado com o fechamento por endereço. | 7.4 |
| **Fech.Lote** | Saldo de cada lote no último fechamento. | 7.5 |
| **Fech.End.** | Saldo de cada endereço no último fechamento. | 7.5 |
| **A Endereçar** | Entradas ainda não endereçadas. | 7.6 |
| **Kardex Arm.** | Histórico do armazém. | 8.1 |
| **Kardex Lote** | Histórico por lote. | 8.2 |
| **Kardex End.** | Histórico por endereço, com usuário. | 8.3 |
| **Movimentos** | Cada Num.Seq. e a quantidade em cada parte do sistema. | 9 |
| **Poder Terc.** | Remessas de/para terceiros e devoluções. | 10 |
| **End. Visitados** | Todos os endereços por onde o produto passou, agrupados por endereço + lote. | 11 |

---

## 4. Cabeçalho – campo a campo

Só **Produto**, **Local** e **Limite** podem ser digitados. Os demais campos são preenchidos pela rotina.

<p align="center">
  <img src="imagens/02-cabecalho.png" alt="Cabeçalho preenchido (YBEY-YP1275, armazém 60)"><br>
  <sub><b>Figura 2</b> — Cabeçalho preenchido (YBEY-YP1275, armazém 60)</sub>
</p>

| Nº | Campo / botão | Descrição |
|---|---|---|
| 1 | **Produto** | Código do produto (`B1_COD`). Digite e aperte **Tab**. Ao sair do campo, os demais dados e o período são preenchidos. |
| 2 | **?** | Pesquisa de produtos (F3). |
| 3 | **Descrição** | Nome do produto no cadastro. |
| 4 | **Local** | Armazém analisado. Vem o armazém padrão (`B1_LOCPAD`) e pode ser trocado; o período é recalculado. |
| 5 | **1 UM** | Primeira unidade de medida. Todas as quantidades da tela estão nela. |
| 6 | **2 UM** | Segunda unidade de medida (colunas "2UM" das listas). |
| 7 | **Fat.Conv.** | Tipo (**M** = multiplica, **D** = divide) e fator de conversão. |
| 8 | **Limite** | Data até onde a análise vai. Vem a data base. Define qual fechamento é usado (seção 4.1). |
| 9 | **Lote** | Controle de lote (`B1_RASTRO`): **LOTE**, **Sub-Lote** ou **NAO**. |
| 10 | **Endereço** | Controle de endereço (`B1_LOCALIZ`): **SIM** ou **NAO**. |
| 11 | **Zona** | Zona de armazenagem (`B5_CODZON`). |
| 12 | **Cliente** | Código/loja e nome do cliente da amarração Produto x Cliente (`SA7`). Com mais de um cliente, mostra o primeiro e "(+N cliente(s))". Sem amarração: "Sem amarração Produto x Cliente". |
| 13 | **Grupo** | Código e descrição do grupo do produto (`B1_GRUPO` / `BM_DESC`). |
| 14 | **EAN** | Código de barras do produto (`B1_CODBAR`). |
| 15 | **Cód. Clac** | Código Clac do produto (`B1_CODCLAC`). Em branco quando não preenchido. |
| 16 | **Último Fechamento** | Data do último fechamento (`B9_DATA`) anterior ao Limite. |
| 17 | **Data Inicial** | Dia seguinte ao último fechamento. |
| 18 | **Data Final** | Igual ao Limite. |
| 19 | **Processar** | Busca as informações e preenche todas as pastas. |
| 20 | **Excel** | Exporta a pasta aberta ou todas (seção 13). |
| 21 | **Seq. Abastec.** | Sequência de abastecimento do produto no armazém (seção 12). |
| 22 | **Sair** | Fecha a rotina. |

### 4.1 Período

A conta da análise é sempre:

> **saldo do fechamento + entradas – saídas do período = saldo que deveria existir**, comparado com o saldo gravado hoje.

- **Último Fechamento** = fechamento mais recente antes do Limite.
- **Data Inicial** = dia seguinte ao fechamento.
- **Data Final** = Limite.

> 💡 Quase nunca é preciso mudar o **Limite**. Para ver só um pedaço do kardex, use o **Filtrar Período** (seção 14), que não mexe no cálculo.

Quando **Último Fechamento** fica em branco, o produto **nunca teve fechamento** no armazém antes do Limite: o Saldo Inicial fica zerado e a rotina considera todas as movimentações.

### 4.2 Produto que não controla lote

Quando **Lote = NAO**, as pastas **Lote x Mov.**, **Lote x End.**, **Fech.Lote** e **Kardex Lote** **somem** da tela. Ao informar um produto com lote, elas voltam.

<p align="center">
  <img src="imagens/03-abas-sem-lote.png" alt="Produto YBEB2C-17, sem lote: pastas de lote escondidas"><br>
  <sub><b>Figura 3</b> — Produto YBEB2C-17, sem lote: pastas de lote escondidas</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Lote = NAO** | Produto não controla lote. |
| 2 | **Pastas** | Ficam: Saldo, End. x WMS, Fechamentos, Fech.End., A Endereçar, Kardex Arm., Kardex End., Movimentos e Poder Terc. |

> Se a tela estava em uma pasta de lote na troca do produto, ela volta para a pasta **Saldo**. Pastas escondidas não entram na exportação **Todas**.

---

## 5. Processar a consulta

1. Clique no **início** do campo **Produto**, digite o código e aperte **Tab**.
2. Confira a descrição, o armazém e o período.
3. Se precisar, troque o **Local** e aperte **Tab**.
4. Clique em **Processar**.

### 5.1 Aviso de fechamento atrasado

Ao clicar em **Processar**, se o último fechamento tiver **90 dias (3 meses) ou mais** em relação ao Limite, aparece o aviso abaixo.

<p align="center">
  <img src="imagens/04-alerta-fechamento.png" alt="Aviso de fechamento atrasado"><br>
  <sub><b>Figura 4</b> — Aviso de fechamento atrasado</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Último Fechamento** | Data usada no cálculo (30/04/2026 no exemplo). |
| 2 | **Mensagem** | Data do fechamento e há quantos dias ele foi feito (217 no exemplo). |
| 3 | **Fechar** | Fecha o aviso. **A consulta continua normalmente.** |

- O aviso aparece **uma vez por produto e armazém**; não se repete ao processar de novo.
- Sem nenhum fechamento, aparece outro aviso: a análise considera todas as movimentações desde o início e pode demorar mais.

> ⚠️ Avise o **responsável pelo fechamento de estoque** do armazém. O fechamento é feito pelo próprio pessoal do estoque.

### 5.2 Processamento

<p align="center">
  <img src="imagens/05-aguarde.png" alt="Janela de andamento"><br>
  <sub><b>Figura 5</b> — Janela de andamento</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Aguarde / etapa** | Etapa em andamento (saldo inicial, lotes, endereços, kardex, usuários...). |
| 2 | **Barra** | Avanço do processamento. |
| 3 | **Cancelar** | Interrompe. Use só se informou o produto errado. |

O tempo depende da quantidade de movimentos desde o fechamento (no exemplo, 7 meses, cerca de 1 minuto e meio).

### 5.3 Produto não cadastrado

<p align="center">
  <img src="imagens/06-produto-nao-cadastrado.png" alt="Produto não cadastrado"><br>
  <sub><b>Figura 6</b> — Produto não cadastrado</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Produto** | Código errado ou com espaços antes. |
| 2 | **Mensagem** | `Produto não cadastrado !!!` |
| 3 | **Fechar** | Fecha a mensagem. Apague o campo (Backspace a partir do fim) e digite de novo, ou use o **?**. |

---

## 6. Pasta Saldo

Resumo do estoque do produto no armazém.

<p align="center">
  <img src="imagens/07-pasta-saldo.png" alt="Pasta Saldo depois de processar"><br>
  <sub><b>Figura 7</b> — Pasta Saldo depois de processar</sub>
</p>

| Nº | Quadro | Descrição |
|---|---|---|
| 1 | **Saldo Inicial (Fechamento)** | Saldo no último fechamento. **Armazém** (`B9_QINI`), **Lote** (soma `BJ_QINI`), **Endereço** (soma `BK_QINI`). |
| 2 | **Saldo Movimentação** | Saldo calculado pelo histórico. **Kardex** (fechamento + `SD1`/`SD2`/`SD3`), **Lote** (pelo `SD5`), **WMS** (pelo `SDB`, mais o a endereçar). |
| 3 | **Saldo Atual** | Saldo gravado hoje. **Armazém** (`B2_QATU`), **Lote** (soma `B8_SALDO`), **Endereço** (soma `BF_QUANT`, mais o a endereçar). |
| 4 | **Saldo a Endereçar** | **Armazém** (`B2_QACLASS`), **Lote** (soma `B8_QACLASS`), **Pendente** (soma `DA_SALDO`). |
| 5 | **Status do Saldo** | **OK** (verde) ou **DIVERGÊNCIA** (vermelho). |
| 6 | **Poder de Terceiros** | De terceiros em nosso poder e Nosso em poder de terceiros: **Notas** (`SB6`) x **Armazém** (`B2_QTNP` / `B2_QNPT`). Devem ser iguais. |
| 7 | **Divergências** | Botões acesos quando há diferença. O clique leva à pasta do detalhe. |
| 8 | **Diagnóstico** | Produto, armazém, controle, período e explicação de cada diferença. Tudo certo: `Nenhuma divergência encontrada.` |

**Exemplo (Figura 7):** no fechamento havia 5.513 no armazém e nos lotes, e 5.509 nos endereços (4 estavam a endereçar). Pelo histórico o saldo chega a 2.509 em Kardex, Lote e WMS, igual ao saldo atual. Há 2 a endereçar. Status **OK**.

> 💡 **Saldo Movimentação deve ser igual ao Saldo Atual.** O Saldo Inicial é do fechamento e normalmente é diferente: isso não é erro.

### Regra do status

| Controle do produto | O que precisa bater |
|---|---|
| Lote e endereço | Kardex, Mov. Lote, Mov. WMS, saldo do armazém, dos lotes e dos endereços; fechamento do armazém e dos lotes; a endereçar do armazém e dos lotes. |
| Só endereço | Kardex, Mov. WMS, saldo do armazém e dos endereços; a endereçar do armazém e o pendente. |
| Só lote | Kardex, Mov. Lote, saldo do armazém e dos lotes; fechamento do armazém e dos lotes. |
| Sem lote e sem endereço | Kardex e saldo do armazém. |

Em todos os casos o **Poder de Terceiros** também precisa bater. O poder de terceiros considera só remessas cuja TES atualiza estoque (`F4_ESTOQUE = S`).

### Botões de Divergências

| Botão | Indica que | Leva para |
|---|---|---|
| **Fechamento: Lote x Endereço** | No fechamento, o total por lote não bate com o total por endereço. | Fechamentos |
| **Saldo: Lote x Endereço** | Hoje, o saldo de um lote não bate com os endereços dele. | Lote x End. |
| **A Endereçar x Lote** | O a endereçar não bate entre armazém e lotes. | A Endereçar |
| **Movimentos (NF x Lote x WMS)** | Algum movimento tem quantidade diferente entre nota, lote e endereço. | Movimentos |
| **Saldo do Lote x Kardex** | O saldo de um lote é diferente do histórico dele. | Kardex Lote |
| **Saldo do Endereço x Kardex** | O saldo de um endereço é diferente do histórico dele. | Kardex End. |
| **Poder de Terceiros** | Notas de poder de terceiros não batem com o armazém, ou uma remessa não bate com as devoluções. | Poder Terc. |

---

## 7. Pastas de detalhe

Todas são preenchidas pelo **Processar** do cabeçalho. O **Processar** de cada pasta atualiza só ela.

> 💡 A linha selecionada fica em vermelho. Use a barra de baixo para ver as colunas da direita. Em várias pastas, o **duplo clique** em uma linha abre o detalhe na lista de baixo.

### 7.1 Lote x Mov.

<p align="center">
  <img src="imagens/08-lote-x-mov.png" alt="Lote x Mov. com o lote AUTO130411 aberto"><br>
  <sub><b>Figura 8</b> — Lote x Mov. com o lote AUTO130411 aberto</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Saldo por Lote** | Lotes do produto no armazém (`SB8`). |
| 2 | **Lote => Mov.** | Lotes como ponto de partida; duplo clique mostra os movimentos do lote embaixo. |
| 3 | **Lote e Num.Lote** | Agrupa por lote e sub-lote. |
| 4 | **Lote** | Agrupa só por lote. |
| 5 | **Pesquisar** | Procura um lote. |
| 6 | **Linha do lote** | Data, lote, validade, saldo, quantidade original, empenho e 2ª UM. |
| 7 | **Status** | **OK** ou **Problema**, depois de **Analisar**. |
| 8 | **Mov. Lote** | Movimentos do lote escolhido (`SD5`). |
| 9 | **Mov. => Lote** | Lista todos os movimentos de lote; duplo clique mostra o lote. |
| 10 | **Analisar** | Confere o saldo de cada lote com os movimentos e preenche o Status. |
| 11 | **Pesquisar** | Procura nos movimentos. |
| 12 | **Linha SBJ** | Saldo do lote no fechamento (ponto de partida). |
| 13 | **Saldo** | Saldo depois de cada movimento. |

### 7.2 End. x WMS

<p align="center">
  <img src="imagens/09-end-x-wms.png" alt="End. x WMS com o endereço 2519101 aberto"><br>
  <sub><b>Figura 9</b> — End. x WMS com o endereço 2519101 aberto</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Saldo por Endereço** | Endereços com lote e quantidade (`SBF`). |
| 2 | **End. => WMS** | Endereços como ponto de partida; duplo clique mostra os movimentos. |
| 3 | **Pesquisar** | Procura um endereço. |
| 4 | **Status** | **OK** ou **Problema**, depois de **Analisar**. |
| 5 | **Estrutura** | Estrutura física do endereço (PULMAO, PICKING...). |
| 6 | **Status End** | Situação do endereço (ex.: Ocupado). |
| 7 | **Mov. WMS** | Movimentos do endereço (`SDB`). |
| 8 | **WMS => End.** | Lista **todos** os movimentos de endereço do produto (Figura 10). Pode levar alguns segundos. |
| 9 | **Analisar** | Confere cada endereço com os movimentos. |
| 10 | **Pesquisar** | Procura nos movimentos. |
| 11 | **Fech. Endereço** | Saldo do endereço no fechamento. Sem movimento no período, só esta linha aparece. |

<p align="center">
  <img src="imagens/10-wms-usuario.png" alt="Todos os movimentos WMS, rolados para a direita"><br>
  <sub><b>Figura 10</b> — Todos os movimentos WMS, rolados para a direita</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **WMS => End.** | Botão usado para listar todos os movimentos. |
| 2 | **Num.Seq.** | Número do movimento (use na pasta Movimentos). |
| 3 | **Usuário** | Quem endereçou, separou ou transferiu (`DB_USERLGI`). Em branco quando o movimento foi automático. |

### 7.3 Lote x End.

<p align="center">
  <img src="imagens/11-lote-x-end.png" alt="Lote x End."><br>
  <sub><b>Figura 11</b> — Lote x End.</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Saldo por Lote** | Saldo, empenho, a classificar e 2ª UM de cada lote. |
| 2 | **A Classificar** | Parte do lote ainda não endereçada. |
| 3 | **Status** | **OK** ou **Analisar**. |
| 4 | **Saldo por Endereço** | Soma dos endereços de cada lote. |
| 5 | **Processar** | Refaz a comparação. |

> **Regra:** saldo do lote – a classificar = soma dos endereços do lote.

### 7.4 Fechamentos

<p align="center">
  <img src="imagens/12-fechamentos.png" alt="Fechamentos"><br>
  <sub><b>Figura 12</b> — Fechamentos</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Fech. Lote** | Saldo de cada lote no fechamento (`SBJ`). |
| 2 | **Fech. Endereço** | Soma dos endereços de cada lote no fechamento (`SBK`). |
| 3 | **Status** | **OK** quando batem. |
| 4 | **Processar** | Refaz a comparação. |

### 7.5 Fech.Lote e Fech.End.

<p align="center">
  <img src="imagens/13-fech-lote.png" alt="Fech.Lote"><br>
  <sub><b>Figura 13</b> — Fech.Lote</sub>
</p>

<p align="center">
  <img src="imagens/14-fech-end.png" alt="Fech.End."><br>
  <sub><b>Figura 14</b> — Fech.End.</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Lista** | Fech.Lote: lote, sub-lote, validade e quantidade no fechamento. Fech.End.: endereço, lote e quantidade no fechamento. |
| 2 | **Processar** | Recarrega a lista. |
| 3 | **Pesquisar** | Procura um lote ou endereço. |

### 7.6 A Endereçar

<p align="center">
  <img src="imagens/15-a-enderecar.png" alt="A Endereçar"><br>
  <sub><b>Figura 15</b> — A Endereçar</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **A endereçar no armazém** | Total pendente indicado pelo armazém (`B2_QACLASS`). |
| 2 | **Lista** | Cada entrada pendente (`SDA`): data, lote, a classificar, saldo e quantidade original. |
| 3 | **Origem** | Origem da entrada (ex.: NF Entrada), com documento, série, fornecedor e loja. |
| 4 | **Saldo por Lote** | A mesma pendência vista pelos lotes. |
| 5 | **Processar** | Recarrega a pasta. |
| 6 | **Status** | **OK** quando a pendência bate entre entrada e lote. |

---

## 8. Pastas Kardex

Histórico em ordem de data, começando no fechamento, com o saldo depois de cada movimento.

### 8.1 Kardex Arm.

<p align="center">
  <img src="imagens/16-kardex-arm.png" alt="Kardex Arm."><br>
  <sub><b>Figura 16</b> — Kardex Arm.</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Saldo Final** | Saldo depois do último movimento. Não muda com o filtro. |
| 2 | **Filtrar Período** | Mostra só um período (seção 14). |
| 3 | **Processar** | Recalcula o kardex do armazém. |
| 4 | **Fechamento** | Saldo do último fechamento. |
| 5 | **TES/TM** | Até 500 entrada; acima de 500 saída. |
| 6 | **Saldo** | Saldo depois de cada movimento. |
| 7 | **Num.Seq.** | Número do movimento. |
| 8 | **Usuário** | Para Mov. Interno, quem fez o movimento (`D3_USUARIO`). Em branco para notas. |

**Origem** pode ser: Fechamento, NF Entrada, NF Saída ou Mov. Interno. O último saldo deve ser igual ao Saldo Atual do armazém.

### 8.2 Kardex Lote

Cada lote é um bloco: **Fech. Lote**, movimentos e linha **Saldo**. Só para produto com lote.

<p align="center">
  <img src="imagens/17-kardex-lote.png" alt="Kardex Lote com filtro de 05/05 a 07/05"><br>
  <sub><b>Figura 17</b> — Kardex Lote com filtro de 05/05 a 07/05</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Pesquisa Diferença - Próxima** | Vai para o próximo lote com saldo calculado diferente do saldo atual. |
| 2 | **Pesquisa Diferença - Anterior** | Volta para o lote com diferença anterior. |
| 3 | **Processar** | Recalcula o kardex por lote. |
| 4 | **Filtrar Período** | Com filtro, mostra o período (ex.: "Filtro: 05/05 a 07/05"). |
| 5 | **Fech. Lote** | Início do bloco: saldo no fechamento. |
| 6 | **Saldo** | Saldo do lote depois de cada movimento. |

> Quando o saldo calculado do lote é diferente do saldo atual, a linha **Saldo** mostra na coluna Num.Seq. o texto `Saldo SB8: x  Diferença: y`.

### 8.3 Kardex End.

<p align="center">
  <img src="imagens/18-kardex-end.png" alt="Kardex End. com o usuário de cada movimento"><br>
  <sub><b>Figura 18</b> — Kardex End. com o usuário de cada movimento</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Fech. Endereço** | Início do bloco: saldo do endereço no fechamento. |
| 2 | **Mov. WMS** | Movimentos do endereço. |
| 3 | **Saldo** | Fim do bloco: saldo calculado. Se diferente do saldo atual, a diferença aparece na coluna Num.Seq. |
| 4 | **Usuário** | Quem fez cada movimento. |
| 5 | **Saldo Final** | Soma dos endereços (2.507). Menor que o do armazém (2.509) pelas 2 unidades a endereçar. |
| 6 | **Pesquisa Diferença** | Próximo / anterior endereço com diferença. |

> 💡 **Duplo clique** em um movimento do Kardex Lote ou do Kardex End. abre o movimento na pasta **Movimentos**.

---

## 9. Pasta Movimentos

Cada linha é um **Num.Seq.**; as colunas mostram a quantidade do mesmo movimento em cada parte do sistema. Em um movimento correto, as quantidades batem (ex.: NF Saída 1, Lote Saída 1, WMS Saída 1).

<p align="center">
  <img src="imagens/19-movimentos.png" alt="Movimentos com filtro de período"><br>
  <sub><b>Figura 19</b> — Movimentos com filtro de período</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Somente Movimento Com Diferença** | Deixa só os movimentos que não batem. **Processar** volta a mostrar tudo. |
| 2 | **Processar** | Recarrega a lista. |
| 3 | **Pesquisar** | Procura um Num.Seq. ou outra coluna (Figura 21). |
| 4 | **Visualizar** | Abre o movimento selecionado (Figura 22). |
| 5 | **Período** | Filtro de período (seção 14). Com filtro, mostra **Período (\*)**. |
| 6 | **Num.Seq.** | Número do movimento. |
| 7 | **Quantidades** | NF Entrada, NF Saída, Mov.Int.Ent., Mov.Int.Saída, Lote Ent., Lote Saída, WMS Ent., WMS Saída. |

Colunas da direita:

| Coluna | Descrição |
|---|---|
| **Origem** | NF Entrada, NF Saída, Mov. Interno, Mov. Lote, Mov. WMS ou A Endereçar. |
| **Status** | **OK** quando as quantidades batem. |
| **Data / Documento / Serie** | Data e documento. |
| **Clie.Forn / Loja** | Cliente ou fornecedor da nota. |
| **Serviço / Status Serviço** | Serviço do WMS ligado ao movimento e sua situação. |
| **Serviço Pendente** | "Sim" quando há serviço do WMS não executado. |
| **Usuário** | Quem fez o movimento. Mov. Interno: `D3_USUARIO`; demais: usuário de inclusão (`*_USERLGI`). Em branco quando automático. |

<p align="center">
  <img src="imagens/20-movimentos-usuario.png" alt="Coluna Usuário na pasta Movimentos"><br>
  <sub><b>Figura 20</b> — Coluna Usuário na pasta Movimentos</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Usuário** | Nome de quem fez o movimento. |
| 2 | **Linha encontrada** | Movimento interno TCBS22, localizado pelo **Pesquisar**. |

> 💡 **Duplo clique** em uma linha leva ao movimento na pasta **Kardex End.**

### 9.1 Pesquisar

<p align="center">
  <img src="imagens/21-pesquisar.png" alt="Pesquisar"><br>
  <sub><b>Figura 21</b> — Pesquisar</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Campo** | Coluna onde procurar (ex.: Num.Seq.). |
| 2 | **Valor** | Valor procurado (ex.: YIRLRZ). |
| 3 | **Pesquisar** | Seleciona a linha encontrada. |
| 4 | **Sair** | Fecha a janela. |

### 9.2 Visualizar

Selecione a linha e clique em **Visualizar**. A janela mostra todas as partes do movimento. É **somente leitura**.

<p align="center">
  <img src="imagens/22-visualizar.png" alt="Visualizar Movimento – Num.Seq. YIRLRZ"><br>
  <sub><b>Figura 22</b> — Visualizar Movimento – Num.Seq. YIRLRZ (transferência entre endereços)</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Título** | Num.Seq. visualizado. |
| 2 | **MOV. INTERNO** | Saída de 1 do endereço 2320202 (TES 999, CF RE4) e entrada de 1 no DS60 (TES 499, CF DE4). |
| 3 | **MOV. LOTE** | A mesma unidade no lote AUTO133171. |
| 4 | **MOV. WMS** | A mesma unidade saindo de 2320202 e entrando em DS60. Todas as partes iguais: movimento correto. |
| 5 | **TES** | 999 saída; 499 entrada. |
| 6 | **CF** | RE4 saída da origem; DE4 entrada no destino. |
| 7 | **Endereço** | Origem e destino. |
| 8 | **Sair** | Fecha a janela. |

<p align="center">
  <img src="imagens/23-visualizar-usuario.png" alt="Visualizar rolado para a direita"><br>
  <sub><b>Figura 23</b> — Visualizar rolado para a direita: coluna Usuário</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Usuário** | Quem fez cada parte. Em branco quando gerada automaticamente. |

---

## 10. Pasta Poder Terc.

<p align="center">
  <img src="imagens/24-poder-terc.png" alt="Poder Terc."><br>
  <sub><b>Figura 24</b> — Poder Terc. (produto sem poder de terceiros)</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Totais** | De terceiros em nosso poder e Nosso em poder de terceiros: Notas x Armazém. Devem ser iguais. |
| 2 | **Todas as Remessas** | Mostra todas, inclusive devolvidas. |
| 3 | **Somente Pendentes** | Só as remessas com saldo. |
| 4 | **Processar** | Recarrega a pasta. |
| 5 | **Remessas** | Tipo, emissão, documento, cliente/fornecedor, TES, atualiza estoque, quantidade original, devolvido, saldo da nota, saldo calculado, quantidade liberada e status (`SB6`). |
| 6 | **Devoluções** | Duplo clique na remessa mostra aqui as devoluções. |

---

## 11. Pasta End. Visitados

Lista **todos os endereços por onde o produto passou** no armazém, com **uma linha por endereço + lote**. Em cada linha aparecem quando o produto entrou e saiu, quanto entrou e saiu, quanto deveria haver, quanto o sistema diz que há e quem fez o último movimento.

Serve para:

- seguir o **caminho de um pallet ou lote** pelo armazém (ex.: pallet perdido);
- descobrir **em quais endereços o produto já esteve**, inclusive os que hoje estão vazios;
- achar o endereço onde o **saldo do sistema não bate** com os movimentos.

**Fonte dos dados:** movimentos do WMS (`SDB`, sem estornos e só os que atualizam estoque), fechamento por endereço (`SBK`) e saldo atual por endereço (`SBF`). A estrutura vem do cadastro de endereços (`SBE` / `DC8`). Tudo é somado no banco em uma única consulta, por isso a pasta é rápida mesmo em produto com muito movimento.

A pasta é preenchida pelo **Processar** do cabeçalho e abre no modo **Desde o fechamento**.

### Botões e modos

| Botão | O que faz |
|---|---|
| **Desde o fechamento** | Mostra só o período da análise (do dia seguinte ao último fechamento até o Limite) e parte do saldo de cada endereço no fechamento. É o modo em que **Saldo Calculado** e **Diferença** são confiáveis. |
| **Todo o histórico** | Mostra **todos** os endereços por onde o produto já passou, sem limite de data (no exemplo, desde 08/2024). Não usa fechamento; o Saldo Calculado é a soma de tudo que entrou menos tudo que saiu. |
| **Processar** | Recarrega a pasta no modo atual. |

O botão do modo que já está ativo fica desabilitado. A linha de cima mostra o modo e quantas linhas (endereço + lote) foram encontradas.

<p align="center">
  <img src="imagens/25-end-visitados-historico.png" alt="End. Visitados – Todo o histórico (colunas da esquerda)"><br>
  <sub><b>Figura 25</b> — End. Visitados – Todo o histórico (LIV220, armazém 70), colunas da esquerda</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **End. Visitados** | Última pasta da tela. Use as setas para chegar até ela. |
| 2 | **Linha de informação** | Modo atual e quantidade de endereços/lotes (no exemplo, "Todo o histórico do produto no armazém 70 \| 40 endereço(s)/lote(s)"). |
| 3 | **Desde o fechamento** | Volta ao período da análise. |
| 4 | **Todo o histórico** | Mostra todos os endereços desde o primeiro movimento. Desabilitado quando já está neste modo. |
| 5 | **Processar** | Recarrega a pasta. |
| 6 | **Endereço** | Endereço por onde o produto passou (ex.: `BLOC`, `0928102`, `DS70`). |
| 7 | **Estrutura** | Estrutura física do endereço (PICKING, PULMAO, DOCA...). |
| 8 | **Lote** | Lote que passou pelo endereço. Em branco para produto sem lote (como o LIV220). |
| 9 | **Primeira passagem** | Data do primeiro movimento do produto/lote naquele endereço. |
| 10 | **Última passagem** | Data do último movimento naquele endereço. |
| 11 | **Movimentos** | Quantos movimentos houve ali. |
| 12 | **Fechamento** | Quantidade no último fechamento. No modo Todo o histórico fica sempre 0. |
| 13 | **Linha DS70** | Doca: 334 movimentos e 13.662 unidades que entraram e saíram. É normal a doca ter muito movimento e saldo zero. |
| 14 | **Linha 0930101** | Picking onde o produto está hoje: entraram 10.236, saíram 9.967, Saldo Calculado 269. |

<p align="center">
  <img src="imagens/26-end-visitados-historico-direita.png" alt="End. Visitados – Todo o histórico (colunas da direita)"><br>
  <sub><b>Figura 26</b> — End. Visitados – Todo o histórico, colunas da direita</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Saldo Calculado** | Fechamento + entradas – saídas. Mostra quanto **deveria** existir no endereço. |
| 2 | **Diferença** | Saldo Calculado – Saldo Atual. |
| 3 | **Situação** | Resumo da linha (tabela abaixo). |
| 4 | **Primeira linha (BLOC)** | Endereço por onde o produto passou e saiu tudo: **Vazio (já saiu)**. O **Último usuário** mostra quem fez a última movimentação ali. |
| 5 | **Linha 0930101** | Único endereço **Com saldo**: 269 calculado e 269 no sistema. |

<p align="center">
  <img src="imagens/27-end-visitados-fechamento.png" alt="End. Visitados – Desde o fechamento"><br>
  <sub><b>Figura 27</b> — End. Visitados – Desde o fechamento (01/05/2026 a 04/12/2026), colunas da direita</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Desde o fechamento** | Modo ativo (botão desabilitado). |
| 2 | **Todo o histórico** | Troca para o histórico completo. |
| 3 | **Processar** | Recarrega a pasta. |
| 4 | **Movimentos** | Quantidade de movimentos no período. |
| 5 | **Fechamento** | Saldo do endereço no último fechamento (`SBK`). Ex.: 216 na primeira linha. |
| 6 | **Entradas** | Total que entrou no endereço no período. |
| 7 | **Saídas** | Total que saiu no período. |
| 8 | **Saldo Calculado** | 216 + 1.198 – 1.145 = **269**. |
| 9 | **Saldo Atual** | Saldo gravado hoje no endereço (`SBF`): 269. |
| 10 | **Diferença** | 269 – 269 = 0: o endereço está correto. |
| 11 | **Situação** | **Com saldo**, **Vazio (já saiu)** ou **Diferença**. |
| 12 | **Último usuário** | Quem fez o último movimento no endereço. Em branco quando o movimento foi automático. |
| 13 | **Linha selecionada** | **Duplo clique** abre este endereço/lote na pasta **Kardex End.**, movimento por movimento. |

### 11.1 Como ler

| Situação | Quando aparece | O que significa |
|---|---|---|
| **Com saldo** | Saldo Atual maior que zero e sem diferença | O produto está nesse endereço hoje, e o sistema confere com os movimentos. |
| **Vazio (já saiu)** | Saldo Atual zero e sem diferença | O produto passou por ali e saiu tudo. |
| **Diferença** | Saldo Calculado diferente do Saldo Atual (só no modo **Desde o fechamento**) | O sistema diz uma quantidade, mas os movimentos dizem outra. **É o primeiro lugar para conferir fisicamente.** |

- **Ordem das linhas:** por **lote** e, dentro do lote, pela **primeira passagem**. Lendo de cima para baixo, você vê o **caminho do lote** pelo armazém.
- **Duplo clique** em uma linha leva à pasta **Kardex End.** já posicionada no endereço/lote. Se aparecer "Este endereço/lote não tem movimento no período da análise", a passagem foi antes do último fechamento (só existe no modo Todo o histórico).
- **Último usuário** vem do movimento mais recente do endereço (`DB_USERLGI`).
- No modo **Todo o histórico** a situação **Diferença** não é usada: sem o fechamento como ponto de partida, a conta não é confiável para isso.
- **Excel:** a pasta exporta como as outras (**Excel › Pasta atual** ou **Todas**), com os números sem formatação, prontos para filtrar e somar.

> 💡 **Doca, BLOC e endereços de passagem** costumam ter muitos movimentos e saldo zero. Isso é normal: o produto entra e sai logo em seguida.

### 11.2 Exemplo: pallet perdido

1. Informe o produto e o armazém e clique em **Processar**.
2. Abra a pasta **End. Visitados**.
3. Fique em **Desde o fechamento** se o pallet sumiu depois do último fechamento; use **Todo o histórico** se precisar ir mais para trás.
4. Clique em **Excel › Pasta atual** e, na planilha, **filtre pelo lote** do pallet.
5. Siga as linhas em ordem de **primeira passagem**: é o caminho que o lote fez.
6. Confira primeiro no armazém:
   - endereços com **Diferença**;
   - endereços **Com saldo** que você não esperava;
   - o endereço da **última passagem** do lote.
7. Dê **duplo clique** no endereço suspeito para ver, na pasta **Kardex End.**, cada movimento com data, documento e **Usuário**.

---

## 12. Sequência de Abastecimento

O botão **Seq. Abastec.** mostra, **somente para consulta**, a ordem em que o WMS procura e abastece os endereços do produto no armazém (`DC3`). Não é preciso processar antes.

<p align="center">
  <img src="imagens/28-seq-abastecimento.png" alt="Sequência de Abastecimento"><br>
  <sub><b>Figura 28</b> — Sequência de Abastecimento (YBEY-YP1275, armazém 60)</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Título** | Produto e armazém. |
| 2 | **Ordem** | Prioridade: 01 é o primeiro tipo de endereço usado. |
| 3 | **Estr. Física** | Código da estrutura física. |
| 4 | **Desc. Estrutura** | Nome da estrutura (`DC8_DESEST`): PICKING, PULMÃO, DOCA. |
| 5 | **Cod. Norma** | Norma de paletização. |
| 6 | **Excel** | Exporta a sequência. |
| 7 | **Fechar** | Fecha a janela. |

<p align="center">
  <img src="imagens/29-seq-abastecimento-direita.png" alt="Sequência de Abastecimento – colunas da direita"><br>
  <sub><b>Figura 29</b> — Sequência de Abastecimento – colunas da direita</sub>
</p>

| Nº | Coluna | Descrição |
|---|---|---|
| 1 | **Tp.Endereçam.** | Como o WMS escolhe o endereço (ex.: 3-Endereços Parc. Cheios Sem Misturar Lotes). |
| 2 | **Prior. End.** | Prioridade do endereço (ex.: 1-Picking). |
| 3 | **End. Mínimo** | Quantidade mínima do endereço. |
| 4 | **Tipo Separ.** | Regra de separação (ex.: 3-Quantidade Mínima). |

- As colunas vêm do dicionário da `DC3`; campos com lista de opções mostram código e descrição.
- Sem sequência cadastrada: `Não há Sequência de Abastecimento cadastrada para o produto X no armazém Y.`
- Produto ou armazém em branco: a tela pede para informar.

---

## 13. Exportar para o Excel

1. Depois de processar, clique em **Excel**.
2. Escolha **Pasta atual** ou **Todas**.
3. No navegador a planilha é **baixada**; no Protheus instalado, abre sozinha no Excel.

<p align="center">
  <img src="imagens/30-excel.png" alt="Exportar para Excel"><br>
  <sub><b>Figura 30</b> — Exportar para Excel</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Pasta atual** | Nome da pasta que está aberta. |
| 2 | **Todas** | Uma aba para cada lista de todas as pastas, mais Resumo e Diagnóstico. |
| 3 | **Pasta atual** | Só a pasta aberta. |
| 4 | **Cancelar** | Não exporta. |

- Cada tabela traz no título produto, descrição, armazém e período.
- Nome do arquivo: `ANALISE_<produto>_<armazém>_<data>_<hora>.xlsx`.
- Com **filtro de período**, Kardex e Movimentos são exportados só com as linhas visíveis.
- Pastas escondidas (produto sem lote) não entram em **Todas**.
- Sem processar: `Informe o produto e clique em Processar antes de exportar.`

---

## 14. Filtrar Período

Disponível em **Kardex Arm.**, **Kardex Lote**, **Kardex End.** (botão **Filtrar Período**) e **Movimentos** (botão **Período**).

> ⚠️ **O filtro só esconde linhas.** Os saldos continuam calculados desde o último fechamento: Saldo Final, coluna Saldo, status e pasta Saldo **não mudam**.

<p align="center">
  <img src="imagens/31-filtro-periodo.png" alt="Janela Filtrar Período"><br>
  <sub><b>Figura 31</b> — Janela Filtrar Período</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Explicação** | Filtro só de visualização, data do último fechamento e aviso do Excel. |
| 2 | **Mostrar de** | Primeira data exibida. Vem a Data Inicial. |
| 3 | **até** | Última data exibida. Vem a Data Final. |
| 4 | **Movimentos disponíveis** | Período que pode ser filtrado. |
| 5 | **Aplicar** | Aplica nas 4 pastas ao mesmo tempo. |
| 6 | **Mostrar Tudo** | Tira o filtro. |
| 7 | **Cancelar** | Fecha sem mudar nada. |

<p align="center">
  <img src="imagens/32-filtro-aplicado.png" alt="Kardex Arm. com filtro de 05/05 a 07/05"><br>
  <sub><b>Figura 32</b> — Kardex Arm. com filtro de 05/05 a 07/05</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Botão do filtro** | Mostra o período ("Filtro: 05/05 a 07/05"). Clique para mudar ou tirar. |
| 2 | **Saldo Final** | Continua 2.509. |
| 3 | **Fechamento** | A linha do fechamento sempre aparece. |
| 4 | **Saldo** | A primeira linha filtrada (6.190) já considera tudo desde o fechamento. |

### Regras

- As linhas de fechamento e de saldo de cada lote e endereço sempre aparecem.
- As duas datas são obrigatórias e a inicial não pode ser maior que a final.
- Qualquer **Processar** tira o filtro.
- Sem movimento no período, aparece só a linha do fechamento.

---

## 15. Divergência – o que fazer

1. Leia o **Diagnóstico** no rodapé da pasta Saldo.
2. Clique no botão aceso do quadro **Divergências**.
3. Em Kardex Lote / Kardex End., use **Pesquisa Diferença - Próxima**.
4. Em Movimentos, use **Somente Movimento Com Diferença** e **Visualizar**.
5. Veja na coluna **Usuário** quem fez o movimento.
6. Exporte com **Excel › Todas**.
7. Abra chamado para a T.I. com produto, armazém, a planilha e um print da pasta Saldo.

> ⚠️ Não tente corrigir o saldo por outras rotinas. A correção é feita por um administrador, depois de entender a causa.

---

## 16. Perguntas frequentes

<details>
<summary><b>Apareceu "Produto não cadastrado".</b></summary>

O código está errado ou com espaços antes. Apague o campo, digite de novo ou use o **?**.
</details>

<details>
<summary><b>Não aparecem Incluir, Alterar, Excluir e Parâmetros.</b></summary>

É normal: no modo consulta esses botões não existem.
</details>

<details>
<summary><b>Sumiram as pastas Lote x Mov., Lote x End., Fech.Lote e Kardex Lote.</b></summary>

O produto não controla lote (**Lote = NAO**).
</details>

<details>
<summary><b>Apareceu o aviso de fechamento atrasado.</b></summary>

O último fechamento tem 3 meses ou mais. A consulta funciona, só demora mais. Avise o responsável pelo fechamento de estoque.
</details>

<details>
<summary><b>A coluna Usuário está em branco.</b></summary>

O movimento foi gerado automaticamente (por exemplo, pela nota fiscal) e não tem usuário gravado.
</details>

<details>
<summary><b>Troquei o produto e os números não mudaram.</b></summary>

Clique em **Processar** de novo.
</details>

<details>
<summary><b>Filtrei o kardex e o Saldo Final não mudou.</b></summary>

Correto: o filtro só esconde linhas.
</details>

<details>
<summary><b>O Saldo Final do Kardex End. é menor que o do Kardex Arm.</b></summary>

Normalmente é a mercadoria a endereçar. Confira a pasta **A Endereçar**.
</details>

<details>
<summary><b>O Cliente mostra "(+1 cliente(s))".</b></summary>

O produto está amarrado a mais de um cliente; a tela mostra o primeiro.
</details>

<details>
<summary><b>Seq. Abastec. diz que não há sequência.</b></summary>

Não há sequência cadastrada no armazém. Confira o **Local**.
</details>

<details>
<summary><b>Perdi um pallet. Como vejo por onde o produto passou?</b></summary>

Use a pasta **End. Visitados** (seção 11.2): ela lista todos os endereços por onde o produto/lote passou, com a primeira e a última passagem, o saldo e o último usuário.
</details>

<details>
<summary><b>A planilha do Excel não abriu.</b></summary>

No navegador ela é baixada: abra pela barra de downloads.
</details>

---

## 17. Perfil administrador

Usuários do grupo `000000` veem os códigos das tabelas no lugar dos nomes amigáveis e têm os botões abaixo. Eles só gravam com a manutenção ligada em **Parâmetros**.

| Pasta | Botões só do administrador |
|---|---|
| Cabeçalho | **Parâmetros** |
| Saldo | **Alterar SB9**, **Saldo Atual**, **Alterar SB2** |
| Lote x Mov. | Incluir / Alterar / Excluir lote; Incluir / Alterar / Excluir D5; Incluir, Subtrair e Estornar D5+B8 |
| End. x WMS | Incluir / Alterar / Excluir endereço; Incluir / Alterar / Excluir DB; Incluir, Subtrair e Estornar DB+BF |
| Fech.Lote / Fech.End. | Incluir / Alterar / Excluir |
| A Endereçar | Alterar no SB2, Alterar no SDA, Alterar |
| Movimentos | Incluir SD5, Incluir SDB, Alterar |

| Parâmetro | Conteúdo | Descrição |
|---|---|---|
| `MV_LOTEUNI` | Lógico | Parâmetro padrão. Quando `.T.`, o sub-lote não é usado nos ajustes. |
| Gerar log (`ANALISE.LOG`) | Sim | Registra consultas e ajustes com data, hora, usuário e filial. |
| Permitir manutenção na base | Não | Habilita os botões de ajuste. Sempre inicia desligado e pede confirmação. |
| `MV_XANANLK` | `.T.` (opcional) | Leitura sem bloqueio no SQL Server. Não precisa existir; crie com `.F.` só para desligar. |

---

## 18. Resumo das Regras

1. Usuário comum abre em **modo consulta**: vê todas as pastas e não altera nada.
2. O período vai do dia seguinte ao último fechamento (`SB9`) anterior ao Limite até o Limite.
3. Saldo esperado = fechamento + entradas – saídas; comparado com `SB2`, `SB8` e `SBF`.
4. TM até 500 é entrada, acima de 500 é saída; `DE`, `PR` e `MA` também são entradas.
5. As comparações do status dependem do controle de lote e endereço do produto.
6. Poder de terceiros sempre compõe o status, só com remessas cuja TES atualiza estoque.
7. Fechamento com 90 dias ou mais gera aviso, uma vez por produto e armazém, sem bloquear.
8. Produto sem lote esconde as pastas de lote, também na exportação.
9. O filtro de período só esconde linhas; qualquer Processar tira o filtro.
10. Usuário do movimento: `D3_USUARIO` no movimento interno; `*_USERLGI` nos demais.
11. Seq. Abastecimento (`DC3`) e Visualizar são somente leitura para todos.
12. Consultas e exportações ficam registradas no `ANALISE.LOG`.
13. End. Visitados agrupa os movimentos do WMS (`SDB`) por endereço + lote; no modo Desde o fechamento soma o fechamento (`SBK`) e compara com o `SBF`; no modo Todo o histórico não há limite de data.
14. As consultas da rotina leem o banco sem bloqueio (`WITH (NOLOCK)`), para não ficar parada esperando outra rotina nem travar quem grava. Desliga com `MV_XANANLK = .F.`.

---

## 19. Histórico de versões

| Versão | Data | Alteração |
|---|---|---|
| 2.1 | 04/12/2026 | Nova pasta **End. Visitados** (endereços por onde o produto passou, por endereço + lote, desde o fechamento ou todo o histórico). Leitura sem bloqueio no banco e correção da trava em produtos com muito movimento na pasta Movimentos. |
| 2.0 | 03/12/2026 | Manual refeito: modo consulta com todas as pastas, nomes amigáveis, coluna Usuário (Kardex Arm., End. x WMS, Kardex End., Movimentos, Visualizar), botão Visualizar, Excel, cabeçalho com Cliente/Grupo/EAN/Cód. Clac, aviso de fechamento atrasado, pastas de lote escondidas, Filtrar Período e Seq. Abastecimento. |
| 1.0 | 11/2026 | Primeira versão: modo consulta só com a pasta Saldo. |

---

[⬅ Voltar ao índice](../../README.md)

<p align="center">
  <img src="../../imagens/logo-lisa.png" alt="Lisa" width="110"><br>
  <sub>Lisa Logística Integrada Sulamericana · Tecnologia da Informação</sub>
</p>
