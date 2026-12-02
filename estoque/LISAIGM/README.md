<!-- PADRAO-LISA -->
<p align="center">
  <img src="../../imagens/banner-lisa.png" alt="Lisa Logística Integrada Sulamericana — Documentação de Sistemas" width="100%">
</p>

<h1 align="center">Inventário Cíclico e Geral – LISAIGM</h1>
<p align="center"><b>Estoque</b> · Lisa Logística Integrada Sulamericana</p>

[⬅ Voltar ao índice](../../README.md)

---

## Sumário

- [1. Objetivo](#1-objetivo)
- [2. Antes de começar](#2-antes-de-começar)
- [3. Tela principal](#3-tela-principal)
- [4. Cadastro de Operadores](#4-cadastro-de-operadores)
- [5. Consultar Ciclos e buscar o ciclo](#5-consultar-ciclos-e-buscar-o-ciclo)
- [6. Consulta Mestre](#6-consulta-mestre)
- [7. Excluir ciclo e excluir mestre](#7-excluir-ciclo-e-excluir-mestre)
- [8. Inventário Cíclico](#8-inventário-cíclico)
  - [8.1 Gerar o inventário](#81-gerar-o-inventário)
  - [8.2 Endereços vazios (sem saldo)](#82-endereços-vazios-sem-saldo)
  - [8.3 Acompanhar o ciclo (Escopo)](#83-acompanhar-o-ciclo-escopo)
- [9. Análise de Contagem](#9-análise-de-contagem)
  - [9.1 Cards-resumo e filtro por card](#91-cards-resumo-e-filtro-por-card)
  - [9.2 Colunas e regras](#92-colunas-e-regras)
- [10. Inventário Geral](#10-inventário-geral)
- [11. Mestre Divergente](#11-mestre-divergente)
- [12. Perguntas frequentes](#12-perguntas-frequentes)
- [13. Resumo das Regras](#13-resumo-das-regras)
- [14. Histórico de versões](#14-histórico-de-versões)

---

## 1. Objetivo

A rotina **Inventario** (`LISAIGM`) **cria o inventário do estoque de forma automática**: o usuário escolhe o que quer contar (por exemplo, endereços sem movimento há muito tempo, ou todo o estoque) e o sistema monta os mestres de inventário, acompanha a contagem e mostra as diferenças.

Existem dois tipos de inventário:

| Assunto | Cíclico | Geral |
|---|---|---|
| Quanto do estoque | Parte do estoque, escolhida por filtros. | Todo o estoque endereçado, parte dele ou uma lista em arquivo. |
| Contagens por item | 1 (padrão). | 2 (padrão, editável). |
| Lista de geração (Escopo) | O usuário marca o que vai contar. | Já vem toda marcada. |
| Filtro Mov. Endereco | Disponível. | Desligado. |
| Origem em arquivo TXT/CSV | Não tem. | Tem. |
| Análise de Contagem | 1a Contagem e resultado. | 1a, 2a, 3a Contagem. |
| Mestre Divergente | Não existe. | Existe, para mestres de 1 contagem que não bateram. |

**Fonte:** `LISAIGM.PRW`

**Acesso:** Protheus › Modulo WMS > Personalziados>  **Inventario**.

**Tabelas:** `ZCN` (ciclo) e `ZCM` (itens do ciclo), além das tabelas padrão `CBA`, `CBB`, `CBC`, `SB7` e `SBF`.

### Palavras usadas neste manual

| Palavra | Significado |
|---|---|
| Ciclo | Grupo de itens contados juntos. Cada ciclo tem um código, como `CIC000008`. |
| Mestre | Documento oficial do inventário (ACDA030). Um ciclo gera um ou mais mestres, um por endereço. |
| Endereço | Lugar físico do armazém onde a mercadoria fica. |
| Saldo congelado | Quanto o sistema tinha no endereço quando o inventário foi gerado. A contagem é comparada com ele. |
| Escopo | Lista do que será contado, ou dos itens de um ciclo já gerado. |

> Os nomes de botões e campos aparecem **exatamente como estão na tela** (por exemplo, "Consultar Escopo" e "Ciclo Ja Iniciado", sem acento).

---

## 2. Antes de começar

Ao abrir o programa aparece um aviso. Clique em **Sim** para continuar; em **Nao** o programa fecha e nada é feito.

<p align="center">
  <img src="imagens/01-aviso-inicial.png" alt="Aviso inicial"><br>
  <sub><b>Figura 1</b> — Aviso inicial</sub>
</p>

> ⚠️ **Importante:** enquanto um mestre de inventário estiver aberto, o endereço fica **bloqueado** para qualquer movimentação. Gere o inventário só quando for contar e finalize o mestre logo depois.

> 💡 **Dica:** se os botões de baixo sumirem, reduza o zoom do navegador (**Ctrl** e **-** duas vezes).

---

## 3. Tela principal

Os números em vermelho identificam cada item da tela. Nas tabelas, a coluna **Nº** indica o número correspondente.

<p align="center">
  <img src="imagens/02-tela-principal.png" alt="Tela principal – Geração do Mestre de Inventário"><br>
  <sub><b>Figura 2</b> — Tela principal – Geração do Mestre de Inventário</sub>
</p>

| Nº | Campo / botão | Descrição |
|---|---|---|
| 1 | **Tipo de Inventario** | **Ciclico** ou **Geral**. |
| 2 | **Ciclo Ja Iniciado** | **Nao**: cria inventário novo. **Sim**: trabalha com um ciclo existente (consultar, analisar, excluir, abrir o mestre). |
| 3 | **Grupo De / Ate** | Limita por grupo de produtos. Desligado quando o ciclo já foi iniciado. |
| 4 | **Endereco De / Ate** | Faixa de endereços. Em branco = todos. |
| 5 | **Local (Armazem)** | Depósito a inventariar. |
| 6 | **Ult. Movimentacao** | Data de última movimentação considerada: **Produto** (`SB2`), **Endereco** (`BE_XDTMOV`) ou **Ambos**. |
| 7 | **Data Geracao** e **Cod. Ciclo** | Liberados com Ciclo Ja Iniciado = Sim. Os botões **...** abrem a busca de ciclo. |
| 8 | **Mov. Endereco De / Ate** | Só Cíclico: endereços cuja última movimentação está no período. |
| 9 | **No Contagens** | Quantas contagens por item (1, 2 ou 3). |
| 10 | **Classes** | Classes de produto que entram: A, B e/ou C. |
| 11 | **Coletor** | **Inventario Guiado** e **Recontagem**. No Cíclico ficam travados em Não. |
| 12 | **Origem (Geral)** e **Arquivo** | Só Geral: todos os endereços do filtro ou arquivo TXT/CSV. |
| 13 | **Enderecos sem saldo** | Inclui endereços vazios. **Gerar Lista Sem Saldo** mostra quais são. |
| 14 | **Consultar Escopo** | Lista o que será contado, ou os itens do ciclo já gerado. |
| 15 | **Consultar Ciclos** | Lista os ciclos criados e permite excluir. |
| 16 | **Consulta Mestre** | Lista de mestres. Só habilitado com Ciclo Ja Iniciado = Sim. |
| 17 | **Operadores** | Abre o cadastro de operadores (seção 4). |
| 18 | **Fechar** | Fecha o programa. |

Com **Ciclo Ja Iniciado = Sim** os campos de geração ficam cinza e liberam-se **Data Geracao** e **Cod. Ciclo**:

<p align="center">
  <img src="imagens/03-ciclo-ja-iniciado.png" alt="Tela com Ciclo Ja Iniciado = Sim"><br>
  <sub><b>Figura 3</b> — Tela com Ciclo Ja Iniciado = Sim</sub>
</p>

---

## 4. Cadastro de Operadores

O botão **Operadores** abre o cadastro padrão de operadores do Protheus (`ACDA010`) **sem sair do programa**. Para voltar, clique no **X** do canto superior direito.

<p align="center">
  <img src="imagens/04-operadores.png" alt="Cadastro de operadores (nomes ocultos)"><br>
  <sub><b>Figura 4</b> — Cadastro de operadores (nomes ocultos)</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Incluir** | Cadastra um operador. |
| 2 | **Alterar** | Altera o operador selecionado. |
| 3 | **Visualizar** | Abre só para leitura. |
| 4 | **Outras Ações** | Demais opções do cadastro. |
| 5 | **Pesquisar** | Procura por código, nome ou outro dado. |
| 6 | **Lista** | Filial, código, nome, número, status, intervalo e apontamento simultâneo. |

> ⚠️ É o cadastro padrão: a alteração vale para todas as rotinas que usam o operador.

---

## 5. Consultar Ciclos e buscar o ciclo

### 5.1 Consultar Ciclos

Mostra todos os ciclos já criados (Cíclicos e Gerais) e a situação de cada um.

<p align="center">
  <img src="imagens/05-consulta-ciclos.png" alt="Consulta de Ciclos"><br>
  <sub><b>Figura 5</b> — Consulta de Ciclos</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Situacao** | Filtra: Todos, abertos, em contagem ou encerrados. |
| 2 | **Filtro** | Código do ciclo ou data. |
| 3 | **Lista de ciclos** | Código, tipo, data e hora de geração, e a bolinha de situação. |
| 4 | **Ciclos exibidos** | Quantos aparecem, do total. |
| 5 | **Fechar** | Fecha a janela. |
| 6 | **Exportar Excel** | Salva a lista em planilha. |
| 7 | **Excluir Ciclo** | Apaga o ciclo selecionado (seção 7). |
| 8 | **Legenda** | Explica as bolinhas. |

| Cor | Situação | Significado |
|---|---|---|
| Azul | Em aberto | Ninguém começou a contar. |
| Amarelo | Em contagem | Contagem em andamento. |
| Verde | Encerrado | Todos os itens finalizados. |
| Marrom | Agendado | Reservado para uso futuro. |

> A situação do ciclo **segue a dos mestres** (`CBA_STATUS`).

### 5.2 Buscar o ciclo

Com Ciclo Ja Iniciado = Sim, o botão **...** ao lado de **Cod. Ciclo De / Ate** abre a busca. A lista mostra **só os ciclos do tipo escolhido na tela**. Dê **dois cliques** no ciclo para selecioná-lo.

<p align="center">
  <img src="imagens/06-buscar-ciclo.png" alt="Buscar Ciclo"><br>
  <sub><b>Figura 6</b> — Buscar Ciclo</sub>
</p>

---

## 6. Consulta Mestre

Abre a lista oficial de mestres (ACDA030), **já filtrada** pela filial, armazém, data de geração e ciclo da tela. Para sair, clique no **X**: a tela principal volta como estava.

1. Marque **Ciclo Ja Iniciado = Sim**.
2. Escolha o ciclo em **Cod. Ciclo De / Ate**.
3. Clique em **Consulta Mestre**.

<p align="center">
  <img src="imagens/07-consulta-mestre.png" alt="Lista de mestres de inventário"><br>
  <sub><b>Figura 7</b> — Lista de mestres de inventário</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Incluir** | Cria mestre manualmente. No dia a dia use a geração automática. |
| 2 | **Alterar** | Altera o mestre selecionado. |
| 3 | **Visualizar** | Abre só para leitura. |
| 4 | **Outras Ações** | Excluir, Monitor, Legenda e outras opções. |
| 5 | **Pesquisar** | Procura o mestre. |
| 6 | **Bolinha** | Fase do mestre. |
| 7 | **Colunas** | Filial, código, análise, data, contagens exigidas, almoxarifado e endereço. |

Cada mestre é de **um endereço**. Mestre com data posterior à dos demais foi gerado depois (por exemplo, um Mestre Divergente).

<p align="center">
  <img src="imagens/08-outras-acoes.png" alt="Menu Outras Ações"><br>
  <sub><b>Figura 8</b> — Menu Outras Ações</sub>
</p>

- **Excluir**: só se ninguém começou a contar (seção 7).
- **Monitor**: mostra a contagem em tempo real.
- **Legenda**: explica as cores.

<p align="center">
  <img src="imagens/09-legenda-mestre.png" alt="Legenda do mestre"><br>
  <sub><b>Figura 9</b> — Legenda do mestre</sub>
</p>

| Cor | Situação | Significado |
|---|---|---|
| Verde | Não Iniciado | Ninguém contou. Único caso em que pode excluir. |
| Amarelo | Em Andamento | Contagem iniciada. |
| Cinza | Em Pausa | Contagem pausada. |
| Laranja | Contado | Contou, falta fechar. |
| Azul | Finalizado | Contagem terminada. |
| Branco | Parcialmente Processado | Parte do resultado foi para o estoque. |
| Vermelho | Processado | Resultado lançado no estoque. |
| Cinza escuro | Endereço Sem Saldo | Endereço vazio no sistema. |

---

## 7. Excluir ciclo e excluir mestre

Use quando o inventário foi gerado por engano. **Só é possível excluir se ninguém começou a contar.** Com contagem registrada, o programa não apaga nada e informa o motivo.

### 7.1 Excluir um ciclo

1. Clique em **Consultar Ciclos** e selecione o ciclo.
2. Clique em **Excluir Ciclo**.
3. Confira o código e a quantidade de mestres, e clique em **Sim**.
4. Clique em **Fechar**. Os endereços são liberados.

> ⚠️ A exclusão é definitiva. Se algum mestre já tem contagem, o ciclo é mantido e o programa lista os mestres que não puderam ser excluídos.

### 7.2 Excluir só um mestre

1. Com Ciclo Ja Iniciado = Sim, abra **Consulta Mestre**.
2. Selecione o mestre (verde, **Não Iniciado**).
3. **Outras Acoes** › **Excluir** e confirme.

### 7.3 Excluir mestres pela Análise de Contagem

Na Análise de Contagem (Cíclico e Geral), o botão **Excluir Mestre** lista só os mestres **NÃO INICIADOS e SEM contagem**.

1. Clique em **Excluir Mestre**.
2. Marque os mestres (duplo clique, **Marcar Todos** ou **Inverter**).
3. Clique em **Excluir Selecionados** e confirme.

A análise recarrega sem os mestres excluídos. Se o ciclo ficou sem itens, ele também é apagado.

<p align="center">
  <img src="imagens/10-excluir-mestre.png" alt="Lista Excluir Mestre"><br>
  <sub><b>Figura 10</b> — Lista Excluir Mestre</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | Caixa de marcação | Marca o mestre a excluir. |
| 2 | **Excluir Selecionados** | Apaga os marcados. Definitivo. |
| 3 | Filtro, **Marcar Todos**, **Desmarcar Todos**, **Inverter** | Ajudam a marcar vários. |

---

## 8. Inventário Cíclico

### 8.1 Gerar o inventário

1. Com **Ciclo Ja Iniciado = Nao** e **Tipo de Inventario = Ciclico**, preencha os filtros (armazém, endereços, **Mov. Endereco De / Ate**, classes). **No Contagens** vem 1.
2. Clique em **Consultar Escopo**.

<p align="center">
  <img src="imagens/11-escopo-geracao.png" alt="Escopo de geração"><br>
  <sub><b>Figura 11</b> — Escopo de geração</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Filtro**, **Filtrar**, **Limpar** | Procura endereço ou produto. |
| 2 | **Marcar Todos**, **Desmarcar Todos**, **Inverter** | Marcam ou desmarcam a lista toda. |
| 3 | Quadradinho | Marca a linha (também por duplo clique). Os outros produtos do mesmo endereço marcam junto. |
| 4 | **Gerar Mestre** | Cria o inventário com os marcados. |
| 5 | **Fechar** | Volta sem gerar. |
| 6 | **Exportar Excel** | Salva a lista. |
| 7 | Contador | "Selecionados: X de Y". |

3. Marque os itens e clique em **Gerar Mestre**.
4. Leia a confirmação (itens, contagens e data) e clique em **Sim**.

<p align="center">
  <img src="imagens/12-confirmacao-geracao.png" alt="Confirmação antes de gerar"><br>
  <sub><b>Figura 12</b> — Confirmação antes de gerar</sub>
</p>

5. Ao final aparece **Geracao concluida** com o código do ciclo (**anote-o**).

<p align="center">
  <img src="imagens/13-geracao-concluida.png" alt="Geração concluída"><br>
  <sub><b>Figura 13</b> — Geração concluída</sub>
</p>

> ⚠️ **Endereço em ciclo aberto não gera mestre.** Se algum endereço marcado já estiver em outro ciclo ou mestre aberto, nada é gerado e o programa mostra o ciclo e o mestre. Desmarque o endereço ou exclua/encerre o ciclo antigo.

<p align="center">
  <img src="imagens/14-bloqueio-ciclo-aberto.png" alt="Bloqueio por ciclo em aberto"><br>
  <sub><b>Figura 14</b> — Bloqueio por ciclo em aberto</sub>
</p>

### 8.2 Endereços vazios (sem saldo)

Por padrão o programa **não** inclui endereços vazios. Entra como vazio o endereço que está cadastrado na filial (`SBE`), não está bloqueado e não tem saldo na `SBF`. A lista respeita armazém, faixa de endereço e data de última movimentação (o filtro de Grupo não se aplica). Vale para Cíclico e Geral, com **Ciclo Ja Iniciado = Nao**.

- **Gerar Lista Sem Saldo**: só mostra e permite exportar. Nada é criado.
- **Considerar enderecos sem saldo** + **Consultar Escopo**: a linha aparece como ENDERECO SEM SALDO, sem produto, saldo 0,00. Cada endereço vazio recebe o seu mestre.

| Quem conta encontra | A Análise mostra |
|---|---|
| Endereço realmente vazio | Linha **OK**, status do mestre "Finalizado" ou "Endereco sem saldo". No Escopo, fica como **contado (verde)**. |
| Um produto no endereço | Linha do endereço **Produto Encontrado**, e o produto em linha própria, com a quantidade e **GANHO**. |

> ⚠️ Mais endereços vazios significam mais mestres e mais endereços bloqueados. Use **Gerar Lista Sem Saldo** antes.

### 8.3 Acompanhar o ciclo (Escopo)

Com **Ciclo Ja Iniciado = Sim**, escolha o ciclo e clique em **Consultar Escopo**.

<p align="center">
  <img src="imagens/15-escopo-ciclo.png" alt="Escopo de um ciclo já gerado"><br>
  <sub><b>Figura 15</b> — Escopo de um ciclo já gerado</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Filtro**, **Filtrar**, **Limpar** | Procura endereço ou produto. |
| 2 | Lista | Endereço, produto, descrição, armazém, lote e saldo congelado. |
| 3 | Bolinha | Verde = **Contado**. Cinza = **Pendente**. |
| 4 | **Analise de Contagem** | Abre a análise (seção 9). |
| 5 | **Fechar** | Volta à tela principal. |
| 6 | **Exportar Excel** | Salva a lista. |
| 7 | **Legenda** | Explica as bolinhas. |
| 8 | **Atualiza em** | Relógio da atualização automática (a cada 5 minutos). |

O Escopo segue o status dos mestres: endereço vazio já finalizado aparece como **Contado**.

---

## 9. Análise de Contagem

Compara, para cada item, o saldo congelado com o que foi contado. Abra pelo botão **Analise de Contagem** do Escopo.

No alto, a linha de resumo mostra o total de linhas, finalizados (e quantos com diferença), pendentes, o ciclo, **Contagens: N**, **Total de produtos** e o saldo congelado total.

### 9.1 Cards-resumo e filtro por card

No topo ficam **7 cards com borda colorida**. Eles somam **todas as linhas do ciclo**: o botão **Somente pendentes** e o campo **Filtro** não alteram os números.

<p align="center">
  <img src="imagens/16-cards-resumo.png" alt="Cards-resumo da Análise de Contagem"><br>
  <sub><b>Figura 16</b> — Cards-resumo da Análise de Contagem</sub>
</p>

| Nº | Card | O que mostra |
|---|---|---|
| 1 | **ENDERECOS** (azul-escuro) | Endereços diferentes do ciclo. Embaixo: número de linhas. |
| 2 | **PRODUTOS** (azul) | Produtos diferentes. Não conta o endereço vazio. |
| 3 | **FINALIZADO** (verde) | Linhas finalizadas (situação OK ou Saldo divergente) e o percentual. |
| 4 | **OK** (cinza) | Linhas em que a contagem conferiu e o percentual. |
| 5 | **DIVERGENTES** (laranja) | Linhas com Saldo divergente, Divergente ou Produto Encontrado e o percentual. |
| 6 | **FALTAS** (vermelho) | Linhas com falta (`Situacao Saldo` = FALTA). Embaixo: soma de unidades faltantes. |
| 7 | **GANHOS** (verde-água) | Linhas com ganho (`Situacao Saldo` = GANHO). Embaixo: soma de unidades sobrantes. |

#### Clique no card para filtrar

Os cards também são **botões**. Clicando em um card, a grade mostra **somente as linhas daquela situação**; o card escolhido fica **pintado com um tom mais claro da sua própria cor** e a linha de resumo passa a mostrar **Filtro: ... (clique no card de novo para limpar)**.

<p align="center">
  <img src="imagens/17-filtro-por-card.png" alt="Filtro por card: DIVERGENTES ligado (ciclo CIC000009)"><br>
  <sub><b>Figura 17</b> — Filtro por card: DIVERGENTES ligado (ciclo CIC000009)</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 e 2 | **ENDERECOS** e **PRODUTOS** | Só informativos. Clicar neles **tira o filtro**. |
| 3 | **FINALIZADO** | Mostra só as linhas finalizadas. |
| 4 | **OK** | Mostra só as linhas em que a contagem conferiu. |
| 5 | **DIVERGENTES** | Mostra só Saldo divergente, Divergente e Produto Encontrado. Na figura está ligado. |
| 6 | **FALTAS** | Mostra só as linhas com falta. |
| 7 | **GANHOS** | Mostra só as linhas com ganho. |
| 8 | Linha de resumo | Mostra o filtro ativo e o total em **Exibindo**. |
| 9 | **Limpar** | Apaga o texto do **Filtro** e desliga o filtro do card. |

- Para tirar o filtro: clique **de novo no mesmo card**, em **ENDERECOS**/**PRODUTOS**, ou em **Limpar**.
- O filtro do card funciona **junto** com o campo **Filtro** (texto) e com **Somente pendentes**: a grade mostra só o que atende a tudo.
- Na figura, o ciclo `CIC000009` tem 3.724 linhas, mas só 1 está divergente; por isso a grade mostra 1 linha.

### 9.2 Colunas e regras

<p align="center">
  <img src="imagens/18-analise-esquerda.png" alt="Análise de Contagem – parte esquerda"><br>
  <sub><b>Figura 18</b> — Análise de Contagem – parte esquerda</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Somente pendentes** | Alterna entre só o que falta contar e tudo. |
| 2 | Resumo | Total, finalizados, pendentes, ciclo, contagens e saldo congelado. |
| 3 | **Status Mestre** | Status do mestre (`CBA_STATUS`). |
| 4 | Lista | Uma linha por endereço e produto. Clique no título da coluna para ordenar. |
| 5 | **Fechar** | Fecha a análise. |
| 6 | **Exportar Excel** | Salva em planilha. |
| 7 | **Excluir Mestre** | Mestres que ainda podem ser excluídos (seção 7.3). |

Rolando para a direita aparece o resultado da contagem:

<p align="center">
  <img src="imagens/19-analise-direita.png" alt="Análise de Contagem – colunas de resultado"><br>
  <sub><b>Figura 19</b> — Análise de Contagem – colunas de resultado</sub>
</p>

| Nº | Coluna | Descrição |
|---|---|---|
| 1 | **Saldo Congelado** | Saldo do sistema quando o inventário foi gerado. |
| 2 | **1a Contagem** | O que foi contado. Vazio = ninguém contou, ou endereço vazio sem achado. |
| 3 | **Saldo Contado Final** | Quantidade que valeu ao final. |
| 4 | **Diferenca** | Contado menos congelado. |
| 5 | **Situacao Saldo** | **OK**, **GANHO** (bolinha verde) ou **FALTA** (bolinha vermelha). |
| 6 | **Situacao** | **OK**, **Saldo divergente** ou **Produto Encontrado**. |
| 7 | Linhas | Exemplo de FALTA, GANHO e produtos encontrados em endereços vazios. |

**Regra de um mestre de 1 contagem:**

- Se **alguma** contagem bateu com o saldo congelado, a linha é **OK** (contagem parcial do endereço é esperada).
- Se nenhuma bateu, vale a **última** contagem e a linha fica **Saldo divergente**.
- Endereço vazio, mestre finalizado e nada encontrado: **OK**, saldo final 0.
- Endereço vazio onde se encontrou produto: **Produto Encontrado**; o produto aparece em linha própria com GANHO.

No Cíclico não existe Mestre Divergente: a divergência é acertada no processamento do inventário.

**Botão ?**: com 1 contagem, ela deve bater com o saldo congelado; com 2 ou mais, as contagens devem ser iguais entre si.

<p align="center">
  <img src="imagens/20-ajuda-analise.png" alt="Ajuda da Análise de Contagem"><br>
  <sub><b>Figura 20</b> — Ajuda da Análise de Contagem</sub>
</p>

**Legenda (status do mestre):** guie-se pelo **texto**, não pela cor.

<p align="center">
  <img src="imagens/21-legenda-status-mestre.png" alt="Legenda do status do mestre"><br>
  <sub><b>Figura 21</b> — Legenda do status do mestre</sub>
</p>

| Nº | Situação |
|---|---|
| 0 | Não iniciado |
| 1 | Em andamento |
| 2 | Em pausa |
| 3 | Contado |
| 4 | Finalizado |
| 5 | Processado |
| 6 | Endereço sem saldo |
| 7 | Parcialmente processado |

> 💡 **Duplo clique** em uma linha da Análise abre o **Monitor de Inventário** no mestre daquela linha. Ao fechar, a análise se atualiza.

---

## 10. Inventário Geral

Serve para contar todo o estoque endereçado (ou grande parte dele). Consultar, excluir e exportar funcionam como nas seções 5 a 8.

### 10.1 Gerar

Escolha **Tipo de Inventario = Geral** com **Ciclo Ja Iniciado = Nao**.

<p align="center">
  <img src="imagens/22-tela-geral.png" alt="Tela de geração no modo Geral"><br>
  <sub><b>Figura 22</b> — Tela de geração no modo Geral</sub>
</p>

| Nº | Campo | No Geral |
|---|---|---|
| 1 | **Tipo de Inventario** | Geral. |
| 2 | **Local (Armazem)** | Informe o depósito. |
| 3 | **Mov. Endereco De / Ate** | Desligado. |
| 4 | **No Contagens** | Vem **2** (editável): é quantas contagens iguais fecham o endereço. |
| 5 | **Coletor** | Livre: Inventario Guiado e Recontagem. |
| 6 | **Origem (Geral)** | Todos os enderecos do filtro (padrão) ou **Arquivo TXT/CSV**. |
| 7 | **Arquivo** | Liberado com Origem = Arquivo TXT/CSV. |
| 8 | **Enderecos sem saldo** | Igual à seção 8.2. |

**Arquivo TXT/CSV:** uma linha por endereço, com o **armazém** na primeira coluna e o **endereço** na segunda (por exemplo, `90;0156301`).

> ⚠️ **Geral sem filtro:** ao clicar em **Consultar Escopo** sem nenhum filtro, o programa avisa que vai considerar **todo o estoque endereçado da filial**. Clique em **Sim** só se for isso mesmo.

<p align="center">
  <img src="imagens/23-aviso-geral-sem-filtro.png" alt="Aviso de Geral sem filtro"><br>
  <sub><b>Figura 23</b> — Aviso de Geral sem filtro</sub>
</p>

No Geral a lista abre **toda marcada** ("Selecionados: X de X"). Desmarque o que não for contar, ou filtre antes. Clique em **Gerar Mestre**, confirme e anote o código do ciclo.

<p align="center">
  <img src="imagens/24-escopo-geral.png" alt="Escopo do Geral com todos marcados"><br>
  <sub><b>Figura 24</b> — Escopo do Geral com todos marcados</sub>
</p>

<p align="center">
  <img src="imagens/25-confirmacao-geral.png" alt="Confirmação da geração Geral"><br>
  <sub><b>Figura 25</b> — Confirmação da geração Geral</sub>
</p>

Endereço em ciclo aberto continua **bloqueando a geração** (seção 8.1).

### 10.2 Análise de Contagem no Geral

Igual à seção 9, com o botão a mais **Mestre Divergente** e as colunas **1a, 2a e 3a Contagem**.

<p align="center">
  <img src="imagens/26-analise-geral-esquerda.png" alt="Análise no Geral – parte esquerda"><br>
  <sub><b>Figura 26</b> — Análise no Geral – parte esquerda</sub>
</p>

<p align="center">
  <img src="imagens/27-analise-geral-direita.png" alt="Análise no Geral – colunas de resultado"><br>
  <sub><b>Figura 27</b> — Análise no Geral – colunas de resultado</sub>
</p>

| Nº | Coluna | Descrição |
|---|---|---|
| 1 | **1a Contagem** | Primeira contagem (2a e 3a ficam à direita). |
| 2 | **Saldo Contado Final** | Quantidade que valeu. |
| 3 | **Diferenca** | Contado menos o saldo congelado. |
| 4 | **Situacao Saldo** | OK, GANHO ou FALTA. |
| 5 | **Situacao** | OK, Em contagem, Saldo divergente, Divergente ou Produto Encontrado. |
| 6 | **Mestre Divergente** | **Sim**: o endereço pode ganhar nova contagem. **Nao**: não pode. |

**Regra para o mestre finalizar:**

- **1 contagem:** deve bater com o saldo congelado; se não bater, fica **Saldo divergente**.
- **2 ou mais contagens:** devem ser **iguais entre si** (não se compara com o congelado). Se diferentes, **Divergente**; faltando contagem, **Em contagem**.
- **Endereço vazio onde se achou produto** é tratado como divergente em mestre de 1 contagem.

**Como a Análise junta as rodadas de um endereço:** com novo mestre no mesmo endereço, tudo vira **uma linha**: o saldo congelado é o do mestre original, as contagens viram 1a, 2a, 3a, e mestre, status e saldo final são os do **último** mestre. A linha fica **OK** se a última contagem for igual ao saldo congelado **ou** à contagem anterior; senão continua **Saldo divergente**.

---

## 11. Mestre Divergente

Use quando um endereço contado com **1 contagem** não bateu com o saldo congelado. O programa gera um **mestre novo**, com 1 contagem, **no mesmo ciclo** do endereço.

**Aparece quando:** tipo **Geral**, mestre de **1 contagem**, situação **Saldo divergente** ou **Produto Encontrado** em endereço antes vazio.

**Regras:**

- A data do novo mestre deve ser **posterior** à do último mestre do endereço (mínimo: o dia seguinte).
- Se a nova contagem bater com a anterior, o endereço **não pode** gerar outro.

**Como gerar:**

1. Na Análise de Contagem, clique em **Mestre Divergente**.
2. Marque os endereços (cada linha é um endereço).
3. Clique em **Gerar Selecionados** e confirme com **Sim**.
4. Aparece **Novo mestre gerado com sucesso!** com o ciclo e a quantidade de itens.

<p align="center">
  <img src="imagens/28-mestre-divergente.png" alt="Lista Mestre Divergente"><br>
  <sub><b>Figura 28</b> — Lista Mestre Divergente</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | Caixa de marcação | Marca o endereço que terá novo mestre. |
| 2 | Itens divergentes e Diferença | Produtos divergentes do endereço e a soma da diferença. |
| 3 | **Gerar Selecionados** | Cria o novo mestre. |
| 4 | Contador | Endereços marcados. |

Sem endereços divergentes, o programa avisa que não há o que gerar.

---

## 12. Perguntas frequentes

<details>
<summary><b>O botão Consulta Mestre está cinza.</b></summary>

Marque **Ciclo Ja Iniciado = Sim**.
</details>

<details>
<summary><b>A Análise mostra poucas linhas, mas o ciclo é grande.</b></summary>

Pode haver um card ligado (a linha de resumo mostra "Filtro: ..."). Clique de novo no card, ou em **Limpar**.
</details>

<details>
<summary><b>Não consigo excluir o ciclo.</b></summary>

Algum mestre já tem contagem. O programa mantém o ciclo e mostra o motivo.
</details>

<details>
<summary><b>A lista do Escopo veio vazia.</b></summary>

Os filtros ficaram restritos. Clique em **Limpar** ou confira armazém e datas.
</details>

<details>
<summary><b>O botão Mestre Divergente não aparece.</b></summary>

Só existe no **Geral**, com mestre de 1 contagem.
</details>

<details>
<summary><b>Apareceu "Gerar Mestre - ciclo em aberto".</b></summary>

Algum endereço está em outro ciclo ou mestre aberto. Desmarque-o ou exclua/encerre o ciclo antigo.
</details>

<details>
<summary><b>O ciclo está "Em contagem", mas já contei tudo.</b></summary>

A situação segue a dos mestres. Abra **Consultar Ciclos** de novo e confira a **Consulta Mestre**.
</details>

---

## 13. Resumo das Regras

1. O inventário é sempre **por endereço**, no Cíclico e no Geral.
2. **Cíclico:** 1 contagem, sem Mestre Divergente. **Geral:** 2 contagens (editável), com Mestre Divergente.
3. Endereço com ciclo ou mestre aberto **não gera** novo mestre.
4. Só se exclui ciclo ou mestre **sem contagem**.
5. O status do ciclo (`ZCN`/`ZCM`) segue o status do mestre (`CBA_STATUS`).
6. 1 contagem: vale a que bateu com o congelado; se nenhuma bateu, a última. 2 ou mais: devem ser iguais entre si.
7. Endereço vazio finalizado e sem achado é **OK**; com produto achado é **Produto Encontrado** com GANHO.
8. Os cards somam o ciclo inteiro; clicar em um card filtra a grade, e clicar de novo (ou em Limpar) tira o filtro.
9. As telas de Escopo e Análise se atualizam sozinhas a cada 5 minutos.

---

## 14. Histórico de versões

| Versão | Data | Alteração |
|---|---|---|
| 2.2 | 02/12/2026 | Cards clicáveis que filtram a Análise de Contagem (card ativo com tom mais claro e linha "Filtro: ..."); Total de produtos sem o endereço vazio. |
| 2.1 | 02/12/2026 | Cards-resumo no topo da Análise de Contagem. |
| 2.0 | 01/12/2026 | Manual completo: Cíclico e Geral, Operadores, Mestre Divergente, endereços vazios. |

---

[⬅ Voltar ao índice](../../README.md)

<p align="center">
  <img src="../../imagens/logo-lisa.png" alt="Lisa" width="110"><br>
  <sub>Lisa Logística Integrada Sulamericana · Tecnologia da Informação</sub>
</p>
