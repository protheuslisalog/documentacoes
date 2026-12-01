<!-- PADRAO-LISA -->
<p align="center">
  <img src="../../imagens/banner-lisa.png" alt="Lisa Logística Integrada Sulamericana — Documentação de Sistemas" width="100%">
</p>

<h1 align="center">Números de Série</h1>
<p align="center"><b>Coleta, consulta, validação, baixa e exclusão de números de série</b> · Lisa Logística Integrada Sulamericana</p>

[⬅ Voltar ao índice](../../README.md)

---

## Sumário

- [1. Objetivo](#1-objetivo)
  - [1.1 Objetivo deste manual](#11-objetivo-deste-manual)
  - [1.2 O que é o controle de números de série](#12-o-que-é-o-controle-de-números-de-série)
  - [1.3 Requisitos de acesso](#13-requisitos-de-acesso)
- [2. Parâmetros de Configuração](#2-parâmetros-de-configuração)
- [3. Menu Número Série](#3-menu-número-série)
- [4. Consulta Num.serie (tela principal)](#4-consulta-numserie-tela-principal)
  - [4.1 Tela de números de série](#41-tela-de-números-de-série)
  - [4.2 Outras Ações](#42-outras-ações)
  - [4.3 Legenda](#43-legenda)
  - [4.4 Visualizar](#44-visualizar)
  - [4.5 Pesquisar](#45-pesquisar)
  - [4.6 Consultar](#46-consultar)
- [5. Incluir e Alterar](#5-incluir-e-alterar)
- [6. Coleta de séries por pedido](#6-coleta-de-séries-por-pedido)
- [7. Importar TXT](#7-importar-txt)
  - [7.1 Layout do arquivo](#71-layout-do-arquivo)
- [8. Validar Coleta](#8-validar-coleta)
- [9. Exclusões](#9-exclusões)
  - [9.1 Excluir](#91-excluir)
  - [9.2 Exc Grupo](#92-exc-grupo)
  - [9.3 Exc Entrada](#93-exc-entrada)
  - [9.4 Exc Ped/Campanha](#94-exc-pedcampanha)
- [10. Baixar Série](#10-baixar-série)
- [11. Autorização por usuário e senha](#11-autorização-por-usuário-e-senha)
- [12. Outras rotinas do menu](#12-outras-rotinas-do-menu)
  - [12.1 Lib Num Ser](#121-lib-num-ser)
  - [12.2 Arq Num Serie](#122-arq-num-serie)
  - [12.3 Rel. Num Serie](#123-rel-num-serie)
  - [12.4 Coleta Num Serie](#124-coleta-num-serie)
- [13. Rotinas no coletor](#13-rotinas-no-coletor)
  - [13.1 Excluir séries no coletor](#131-excluir-séries-no-coletor)
  - [13.2 Baixar séries no coletor](#132-baixar-séries-no-coletor)
- [14. Validações e dúvidas frequentes](#14-validações-e-dúvidas-frequentes)
- [15. Mensagens](#15-mensagens)
- [16. Resumo das Regras](#16-resumo-das-regras)
- [17. Regras de Negócio – Resumo](#17-regras-de-negócio--resumo)

---

## 1. Objetivo

### 1.1 Objetivo deste manual

Este manual orienta os usuários da Lisa Logística Integrada Sulamericana na operação de **números de série** no TOTVS Protheus e no coletor: como as séries são registradas na entrada e na saída, e como consultar, validar, baixar e excluir.

O conteúdo segue o menu **Numero Serie** do módulo WMS: a tela principal (Consulta Num.serie) e suas ações, as demais rotinas do menu e as rotinas do coletor.

### 1.2 O que é o controle de números de série

Os números de série ficam gravados na tabela **SZ3**. Cada registro guarda o produto, o número de série, o cliente/loja e a origem:

- **Entrada**: série registrada a partir da **nota fiscal de entrada** (campos Documento e Série).
- **Pedido**: série coletada para o **pedido de venda** (campo Num PV).

| Etapa | O que acontece | Rotina |
|---|---|---|
| Entrada | As séries da nota de entrada são registradas pela coleta, pela importação de TXT ou pela inclusão manual. | Coleta Num Serie, Importar TXT, Incluir |
| Saída | As séries são coletadas para o pedido. Quando o pedido não precisa de coleta, ele é liberado sem serial. | Pedido, Coletor, Lib Num Ser |
| Validação | O conferente valida a coleta do pedido e fica registrado como responsável. | Validar Coleta |
| Baixa | A data da baixa é gravada nas séries do pedido, da campanha ou de uma série. | Baixar Serie (Protheus e coletor) |
| Correção | Exclusão de séries coletadas erradas. | Excluir, Exc Grupo, Exc Entrada, Exc Ped/Campanha |
| Consulta | Consulta, relatório e arquivo das séries. | Consulta Num.serie, Rel. Num Serie, Arq Num Serie |

### 1.3 Requisitos de acesso

- Acesso ao Protheus pelo SmartClient HTML (navegador), no módulo **WMS – Gestão de Armazenagem**.
- Rotinas do menu **Numero Serie** liberadas no seu usuário.
- Para **Exc Entrada**, **Exc Ped/Campanha** e **Baixar Serie**: estar no parâmetro `MV_XUSREXC` da filial, ou ter usuário e senha de quem está (capítulo 11).

> As telas deste manual foram capturadas na base de homologação. Dependendo do seu perfil, alguns botões ou rotinas podem não aparecer para você.

**Fonte:** `INTERNUMS.prw` (tela principal, inclusão, coleta por pedido, importação e validação) e `EXSERPV.prw` (exclusão por NF e por pedido/campanha, baixa e rotinas do coletor).

**Acesso:** Protheus › WMS – Gestão de Armazenagem › Numero Serie.

**Coletor:** `U_EXSERPVC` (excluir séries) e `U_BXSERPVC` (baixar séries).

---

## 2. Parâmetros de Configuração

| Parâmetro | Conteúdo | Descrição |
|---|---|---|
| `MV_XUSREXC` | Caractere | Usuários autorizados (por filial) para Exc Entrada, Exc Ped/Campanha, Baixar Serie e inclusão com documento SEMNF. IDs separados por barra, ex.: `000000/000123`. |
| `MV_XSNLD` | Lógico | Quando `.T.`, exige que a série do pedido tenha sido registrada antes na entrada. Padrão: `.F.` |
| `MV_XSNCVLD` | Caractere | Cliente+loja que exigem a série registrada na entrada. |
| `MV_X0SERIM` | Lógico | Na importação de TXT, completa o número da nota com zeros à esquerda (9 dígitos). Padrão: `.F.` |

---

## 3. Menu Número Série

No módulo **WMS – Gestão de Armazenagem**, as rotinas ficam no grupo **Numero Serie** do menu.

<p align="center">
  <img src="imagens/01-menu.jpg" alt="Menu Numero Serie" width="280"><br>
  <sub><b>Figura 1</b> — Menu Numero Serie no módulo WMS</sub>
</p>

Os números em vermelho identificam cada item da tela. Nas tabelas a seguir, a coluna **Nº** indica o número correspondente.

| Item do menu | Descrição |
|---|---|
| **Lib Num Ser** | Libera um pedido para seguir sem coleta de números de série, informando o motivo. |
| **Arq Num Serie** | Rotina de arquivo de números de série por documento (nota fiscal). |
| **Consulta Num.serie** | Tela principal: consulta, inclusão, coleta por pedido, validação, baixa e exclusões. |
| **Rel. Num Serie** | Relatório de números de série por cliente, período, produto e grupo. |
| **Coleta Num Serie** | Coleta das séries de uma nota fiscal de entrada. |

---

## 4. Consulta Num.serie (tela principal)

### 4.1 Tela de números de série

Ao abrir a rotina, a tela lista as séries com filial, código do grupo, número de série e produto.

<p align="center">
  <img src="imagens/02-tela-principal.jpg" alt="Tela principal"><br>
  <sub><b>Figura 2</b> — Tela principal – séries de entrada</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Incluir** | Inclusão manual de uma série (capítulo 5). |
| 2 | **Alterar** | Altera a série posicionada, com as mesmas validações da inclusão. |
| 3 | **Visualizar** | Mostra todos os campos da série posicionada (item 4.4). |
| 4 | **Outras Ações** | Demais opções da rotina (item 4.2). |
| 5 | **Legenda** | A bolinha indica a origem da série (item 4.3). |
| 6 | **Busca rápida** | Escolha o índice (ex.: Filial + num PV) e digite o valor. |

### 4.2 Outras Ações

<p align="center">
  <img src="imagens/03-outras-acoes.jpg" alt="Outras Ações"><br>
  <sub><b>Figura 3</b> — Menu Outras Ações</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Pesquisar** | Pesquisa por índice (item 4.5). |
| 2 | **Excluir** | Exclui a série posicionada (item 9.1). |
| 3 | **Exc Grupo** | Exclui todas as séries do grupo posicionado (item 9.2). |
| 4 | **Legenda** | Mostra o significado das cores (item 4.3). |
| 5 | **Pedido** | Coleta de séries para um pedido (capítulo 6). |
| 6 | **Consultar** | Lista as séries do grupo posicionado (item 4.6). |
| 7 | **Exc Entrada** | Exclui as séries de uma NF de entrada (item 9.3). |
| 8 | **Exc Ped/Campanha** | Exclui todas as séries de um pedido ou campanha (item 9.4). |
| 9 | **Baixar Serie** | Grava a data da baixa por pedido, campanha ou série (capítulo 10). |
| 10 | **Validar Coleta** | Valida a coleta do pedido (capítulo 8). |
| 11 | **Importar TXT** | Importa séries de entrada de um arquivo texto (capítulo 7). |
| 12 | **Imprimir Browse** | Imprime a lista da tela (padrão do Protheus). |

### 4.3 Legenda

<p align="center">
  <img src="imagens/04-legenda.jpg" alt="Legenda"><br>
  <sub><b>Figura 4</b> — Legenda</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Verde – Pedido** | Série coletada para um pedido de venda (campo Num PV preenchido). |
| 2 | **Vermelho – Entrada** | Série registrada na entrada (sem pedido). |

<p align="center">
  <img src="imagens/05-series-pedido.jpg" alt="Séries de pedido"><br>
  <sub><b>Figura 5</b> — Séries de pedido (verde) – pedido liberado sem serial</sub>
</p>

### 4.4 Visualizar

Mostra os campos da série posicionada. A Figura 6 é uma série de entrada e a Figura 7, uma série de pedido.

<p align="center">
  <img src="imagens/06-visualizar-entrada.jpg" alt="Visualizar série de entrada"><br>
  <sub><b>Figura 6</b> — Visualizar – série de entrada</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Num Serie** | Número de série / IMEI coletado. |
| 2 | **Data Baixa** | Data em que a série foi baixada (capítulo 10). Em branco = não baixada. |
| 3 | **Documento / Serie** | Nota fiscal de entrada (só nas séries de entrada). |
| 4 | **Cli/For e Loja** | Cliente e loja donos da série. |
| 5 | **Num PV** | Pedido de venda (só nas séries de pedido). |
| 6 | **ID usuario** | Usuário que registrou ou validou a série. |
| 7 | **User Lib** | Usuário que liberou o pedido sem serial (Lib Num Ser). |

Outros campos: Cod Grp (grupo da coleta), Cod Prod (produto Lisa), Cod Cliente (código do produto no cliente), Data Entrada/Hora Ent, Nome Arquivo/Arq entrada, Item NF e Ped Cliente.

<p align="center">
  <img src="imagens/07-visualizar-pedido.jpg" alt="Visualizar série de pedido"><br>
  <sub><b>Figura 7</b> — Visualizar – série de pedido liberado sem serial</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Num Serie** | Pedido liberado sem coleta aparece como **LIBERADO SEM SERIAL**. |
| 2 | **Num PV** | Pedido de venda. |
| 3 | **User Lib** | Usuário que liberou. |

### 4.5 Pesquisar

<p align="center">
  <img src="imagens/08-pesquisar.jpg" alt="Pesquisar"><br>
  <sub><b>Figura 8</b> — Pesquisar</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Índice** | Grupo + Série + Produto, Série, Produto + Grupo, Data de entrada, Produto + Série, Pedido, Pedido + Produto ou Cliente + Loja + Documento. |
| 2 | **Chave** | Valor a pesquisar. |
| 3 | **Ok** | Posiciona no registro. |

### 4.6 Consultar

Lista todas as séries do grupo (Cod Grp) posicionado, com produto, série/IMEI, produto do cliente e status de conferência.

<p align="center">
  <img src="imagens/09-consultar.jpg" alt="Consultar"><br>
  <sub><b>Figura 9</b> — Consultar</sub>
</p>

---

## 5. Incluir e Alterar

Ao clicar em **Incluir**, o sistema pede a filial e abre a tela de inclusão. O **Alterar** usa a mesma tela, com os dados da série posicionada.

<p align="center">
  <img src="imagens/10-incluir-filial.jpg" alt="Seleção da filial"><br>
  <sub><b>Figura 10</b> — Seleção da filial</sub>
</p>

<p align="center">
  <img src="imagens/11-incluir.jpg" alt="Incluir"><br>
  <sub><b>Figura 11</b> — Incluir</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Num Serie** | Número de série coletado. |
| 2 | **Cod Prod** | Produto Lisa. |
| 3 | **Cli/For e Loja** | Cliente e loja. |
| 4 | **Num PV** | Preencha para série de **pedido**. |
| 5 | **Documento / Serie** | Preencha para série de **entrada** (nota fiscal). |
| 6 | **Salvar / Cancelar** | Grava ou sai sem gravar. |

### Regra

> - Informe **pedido ou documento**, nunca os dois. Cliente, loja e número de série são obrigatórios.
> - A série não pode ser igual ao código do produto, ao código de barras, ao código CLAC nem ao código do produto no cliente.
> - Se o produto exige **Service Tag**, só a Service Tag deve ser coletada.
> - **Pedido**: o produto precisa estar no pedido, o cliente precisa ser o do pedido, a série não pode se repetir no pedido e a quantidade não pode passar a vendida.
> - **Pedido com controle de entrada** (`MV_XSNLD`, `MV_XSNCVLD` ou produto marcado): a série precisa ter sido registrada antes na entrada.
> - **Documento**: o produto precisa estar na nota do cliente, a série não pode se repetir na nota e a quantidade não pode passar a da nota.
> - **Documento SEMNF**: só usuários do `MV_XUSREXC`.

---

## 6. Coleta de séries por pedido

Registra de uma vez várias séries de um produto em um pedido. Em **Outras Ações**, clique em **Pedido**.

<p align="center">
  <img src="imagens/12-coleta-pedido.jpg" alt="Coleta por pedido"><br>
  <sub><b>Figura 12</b> — Coleta por pedido – pedido e produto</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Pedido** | Número do pedido de venda. |
| 2 | **Produto** | Produto Lisa que está no pedido. |
| 3 | **Ok** | Abre a tela de coleta: cole ou leia as séries, **uma por linha**, e confirme. |

Cada série passa pelas validações do capítulo 5. Também são recusadas séries **em branco**, **repetidas na lista** e com **início diferente** do cadastrado no produto. Se uma série tiver problema, o sistema mostra qual é e **nada é gravado**.

---

## 7. Importar TXT

Importa as séries de **entrada** de um arquivo texto, conferindo com a nota fiscal recebida (SZ7). Em **Outras Ações**, clique em **Importar TXT** e escolha a filial.

<p align="center">
  <img src="imagens/13-importar-txt.jpg" alt="Importar TXT"><br>
  <sub><b>Figura 13</b> — Importar TXT – cliente e loja</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Cliente + loja** | Código do cliente e loja (8 caracteres). No acesso de cliente (módulo ESP), vem do usuário. |
| 2 | **Ok** | Abre a seleção do arquivo .TXT no computador. |

### 7.1 Layout do arquivo

Uma série por linha, colunas separadas por **TAB**, **sem cabeçalho** e **um arquivo por nota fiscal**.

| Coluna | Conteúdo | Descrição |
|---|---|---|
| 1 | Número da NF | No mesmo formato gravado na nota recebida. |
| 2 | Série da NF | No mesmo formato da nota ("1" é diferente de "001"). |
| 3 | CNPJ do emitente | Só números. |
| 4 | Produto do cliente | Precisa estar cadastrado em Produto x Cliente. |
| 5 | Número de série | Não pode ser vazio. |

Exemplo (`→` = TAB):

```
000012345→1→12345678000199→NB-5520→5CG1234XYZ
000012345→1→12345678000199→NB-5520→5CG1234XZA
```

### Regra

> - A nota precisa existir na SZ7 e estar com o **PDF da DANFE enviado**.
> - A série não pode já existir para o mesmo produto.
> - A quantidade de séries por produto precisa ser **igual** à da nota.
> - Qualquer erro cancela o arquivo inteiro: nada é gravado.
> - No Excel, formate as colunas de nota, CNPJ e série como Texto antes de colar e salve como "Texto (separado por tabulações)".

---

## 8. Validar Coleta

Confirma que a coleta do pedido está completa. Posicione em uma série do pedido e, em **Outras Ações**, clique em **Validar Coleta**.

<p align="center">
  <img src="imagens/14-validar-coleta.jpg" alt="Validar coleta"><br>
  <sub><b>Figura 14</b> — Confirmação da validação</sub>
</p>

<p align="center">
  <img src="imagens/15-coleta-validada.jpg" alt="Coleta validada"><br>
  <sub><b>Figura 15</b> — Coleta validada</sub>
</p>

### Regra

> Se a quantidade coletada for diferente da quantidade do pedido (produtos com controle de série), a validação não é feita. Ao validar, **o seu usuário fica registrado como responsável pela coleta**.

---

## 9. Exclusões

| Rotina | O que exclui | Autorização |
|---|---|---|
| Excluir | A série posicionada | – |
| Exc Grupo | Todas as séries do grupo (Cod Grp) posicionado | – |
| Exc Entrada | Séries de uma NF de entrada (inteira ou de um produto) | `MV_XUSREXC` |
| Exc Ped/Campanha | Todas as séries de um pedido ou de uma campanha | `MV_XUSREXC` |

### Regra

> - Séries de pedidos com status **FINALIZADO**, **A EXPEDIR** ou **CONFERIDO** não são excluídas.
> - Registros **"2 EANS DIFERENTES COLETADOS"** só são removidos pela rotina específica do coletor.

### 9.1 Excluir

Posicione na série e, em **Outras Ações**, clique em **Excluir**. Confirme com **Sim**.

<p align="center">
  <img src="imagens/16-excluir.jpg" alt="Excluir série"><br>
  <sub><b>Figura 16</b> — Excluir série</sub>
</p>

### 9.2 Exc Grupo

Exclui todas as séries do grupo (Cod Grp) da linha posicionada. Se uma série do grupo for de pedido bloqueado, a exclusão para nela.

<p align="center">
  <img src="imagens/17-exc-grupo.jpg" alt="Excluir grupo"><br>
  <sub><b>Figura 17</b> — Excluir grupo</sub>
</p>

### 9.3 Exc Entrada

Exclui as séries de **entrada** de uma nota fiscal. Posicione em uma série da nota e, em **Outras Ações**, clique em **Exc Entrada**. A tela abre com os dados da linha.

<p align="center">
  <img src="imagens/18-exc-entrada.jpg" alt="Exc Entrada"><br>
  <sub><b>Figura 18</b> — Exc Entrada – parâmetros</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Cliente/Loja e Nome** | Vêm da linha posicionada e não podem ser alterados. |
| 2 | **Excluir por** | 1 = Nota fiscal (todas as séries da nota) ou 2 = Produto da nota. |
| 3 | **Nota fiscal** | Obrigatória. |
| 4 | **Serie NF** | Série da nota. |
| 5 | **Produto** | Usado só na opção 2. |
| 6 | **Ok** | Mostra o resumo (Figura 19). Clique em **Sim** para excluir. |

<p align="center">
  <img src="imagens/19-exc-entrada-resumo.jpg" alt="Exc Entrada resumo"><br>
  <sub><b>Figura 19</b> — Exc Entrada – resumo antes de excluir</sub>
</p>

### 9.4 Exc Ped/Campanha

Exclui **todas** as séries de um pedido ou de uma campanha (campo Campanha do pedido). Posicione em uma série do cliente e, em **Outras Ações**, clique em **Exc Ped/Campanha**.

<p align="center">
  <img src="imagens/20-exc-ped-campanha.jpg" alt="Exc Ped/Campanha"><br>
  <sub><b>Figura 20</b> — Exc Ped/Campanha – parâmetros</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Cliente/Loja e Nome** | Vêm da linha posicionada. Só são excluídas séries desse cliente. |
| 2 | **Excluir por** | 1 = Pedido ou 2 = Campanha. |
| 3 | **Pedido** | Vem com o pedido da linha. |
| 4 | **Campanha** | Vem com a campanha do pedido da linha (quando houver). |
| 5 | **Ok** | Mostra o resumo com séries, pedidos e pedidos bloqueados (Figura 21). Clique em **Sim** para excluir. |

<p align="center">
  <img src="imagens/21-exc-ped-campanha-resumo.jpg" alt="Exc Ped/Campanha resumo"><br>
  <sub><b>Figura 21</b> — Exc Ped/Campanha – resumo antes de excluir</sub>
</p>

---

## 10. Baixar Série

Grava a **data da baixa** (data base do sistema) nas séries de **pedido**. Posicione em uma série do cliente e, em **Outras Ações**, clique em **Baixar Serie**.

<p align="center">
  <img src="imagens/22-baixar-serie.jpg" alt="Baixar Serie"><br>
  <sub><b>Figura 22</b> — Baixar Serie – parâmetros</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Cliente/Loja e Nome** | Vêm da linha posicionada. Só são baixadas séries desse cliente. |
| 2 | **Baixar por** | 1 = Pedido, 2 = Campanha ou 3 = Série. |
| 3 | **Pedido** | Vem com o pedido da linha. |
| 4 | **Campanha** | Vem com a campanha do pedido (Figura 23). |
| 5 | **Serie** | Vem com a série da linha (usada na opção 3). |
| 6 | **Ok** | Mostra o resumo com a quantidade de séries e a data da baixa (Figura 24). Clique em **Sim** para baixar. |

<p align="center">
  <img src="imagens/23-baixar-serie-campanha.jpg" alt="Baixar Serie com campanha"><br>
  <sub><b>Figura 23</b> — Baixar Serie – pedido com campanha</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Baixar por** | Escolha 2 = Campanha para baixar todos os pedidos da campanha. |
| 2 | **Pedido** | Pedido da linha posicionada. |
| 3 | **Campanha** | Campanha do pedido, já preenchida. |
| 4 | **Serie** | Série da linha posicionada. |

<p align="center">
  <img src="imagens/24-baixar-serie-resumo.jpg" alt="Baixar Serie resumo"><br>
  <sub><b>Figura 24</b> — Baixar Serie – resumo</sub>
</p>

<p align="center">
  <img src="imagens/25-baixa-concluida.jpg" alt="Baixa concluída"><br>
  <sub><b>Figura 25</b> — Baixa concluída</sub>
</p>

Séries **já baixadas** são ignoradas e aparecem no resumo:

<p align="center">
  <img src="imagens/26-series-ja-baixadas.jpg" alt="Séries já baixadas"><br>
  <sub><b>Figura 26</b> — Séries já baixadas</sub>
</p>

### Regra

> - Baixa pedidos em **qualquer status**.
> - A baixa por série pega **só os registros de pedido**; a série da entrada não é alterada. A busca é pelo número **exato**.
> - Registros "2 EANS DIFERENTES COLETADOS" são ignorados.

---

## 11. Autorização por usuário e senha

**Exc Entrada**, **Exc Ped/Campanha** e **Baixar Serie** (no Protheus e no coletor) só podem ser executadas por usuários do parâmetro `MV_XUSREXC`, que é **por filial**. Se o seu usuário não estiver no parâmetro, depois de confirmar o resumo o sistema avisa que você não tem permissão e pede usuário e senha de um autorizado.

<p align="center">
  <img src="imagens/27-sem-permissao.jpg" alt="Sem permissão"><br>
  <sub><b>Figura 27</b> — Aviso de usuário sem permissão</sub>
</p>

<p align="center">
  <img src="imagens/28-autorizacao.jpg" alt="Autorização"><br>
  <sub><b>Figura 28</b> — Autorização – usuário e senha</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Usuário** | Usuário Protheus de uma pessoa autorizada. |
| 2 | **Senha** | Senha desse usuário (o texto fica oculto). |
| 3 | **Ok** | Confere usuário e senha e executa a operação. |

### Regra

> A autorização é recusada quando o usuário **não existe**, a **senha está errada**, o usuário está **bloqueado** ou **não está no `MV_XUSREXC`**. Nesses casos nada é alterado.

---

## 12. Outras rotinas do menu

### 12.1 Lib Num Ser

Libera um pedido para seguir **sem coleta de números de série**. As séries do pedido ficam registradas como **LIBERADO SEM SERIAL** e o usuário que liberou é gravado no campo **User Lib** (Figuras 5 e 7).

<p align="center">
  <img src="imagens/29-lib-num-ser.jpg" alt="Lib Num Ser" width="420"><br>
  <sub><b>Figura 29</b> — Lib Num Ser – motivo da liberação</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Motivo** | Motivo da liberação sem coleta. |
| 2 | **Confirmar** | Libera o pedido. |

### 12.2 Arq Num Serie

Processa os números de série por documento (nota fiscal).

<p align="center">
  <img src="imagens/30-arq-num-serie.jpg" alt="Arq Num Serie" width="400"><br>
  <sub><b>Figura 30</b> — Arq Num Serie – parâmetros</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Documento de / até** | Intervalo de notas fiscais. |
| 2 | **Serie de / até** | Intervalo de séries das notas. |
| 3 | **OK** | Executa a rotina. |

### 12.3 Rel. Num Serie

Relatório dos números de série.

<p align="center">
  <img src="imagens/31-rel-num-serie.jpg" alt="Rel. Num Serie" width="400"><br>
  <sub><b>Figura 31</b> — Rel. Num Serie – cliente, loja e período</sub>
</p>

<p align="center">
  <img src="imagens/32-rel-num-serie-produto.jpg" alt="Rel. Num Serie produto e grupo" width="400"><br>
  <sub><b>Figura 32</b> — Rel. Num Serie – produto e grupo</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Cliente / Loja de / até** | Faixa de clientes. |
| 2 | **Data de / até** | Período. |
| 3 | **Produto de / até** | Faixa de produtos. |
| 4 | **Grupo de / até** | Faixa de grupos de produto. |
| 5 | **OK** | Gera o relatório. |

### 12.4 Coleta Num Serie

Coleta das séries de uma nota fiscal de **entrada**.

<p align="center">
  <img src="imagens/33-coleta-num-serie.jpg" alt="Coleta Num Serie" width="400"><br>
  <sub><b>Figura 33</b> — Coleta Num Serie – nota fiscal</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Nota / Serie** | Nota fiscal de entrada e série. |
| 2 | **Cli/For / Loja** | Cliente/fornecedor e loja da nota. |
| 3 | **OK** | Abre a coleta. |

---

## 13. Rotinas no coletor

No coletor há duas rotinas, com as mesmas regras do Protheus. Como o coletor não tem linha posicionada, **não há filtro por cliente**: confira o cliente mostrado no resumo antes de confirmar. Use **ESC** para voltar ou sair.

| Rotina | Função | Descrição |
|---|---|---|
| Excluir séries | `U_EXSERPVC` | Exclui as séries por pedido ou campanha. |
| Baixar séries | `U_BXSERPVC` | Baixa as séries por pedido, campanha ou série. |

> As telas do coletor abaixo são ilustrativas, com os textos exibidos pela rotina.

### 13.1 Excluir séries no coletor

<p align="center">
  <img src="imagens/34-coletor-excluir.jpg" alt="Coletor excluir" width="300"><br>
  <sub><b>Figura 34</b> — Coletor – exclusão: opção e pedido</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Opção** | 1 = Pedido ou 2 = Campanha. |
| 2 | **Pedido / Campanha** | Digite ou leia o código. |

<p align="center">
  <img src="imagens/35-coletor-excluir-resumo.jpg" alt="Coletor excluir resumo" width="300"><br>
  <sub><b>Figura 35</b> — Coletor – exclusão: resumo</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Cliente** | Cliente/loja encontrado. Se houver mais de um, mostra a quantidade de clientes. |
| 2 | **Séries / Pedidos** | Quantidade que será excluída. Pedidos bloqueados aparecem em linha separada. |
| 3 | **Confirma** | Sim exclui; Não volta. |

<p align="center">
  <img src="imagens/36-coletor-autorizacao.jpg" alt="Coletor autorização" width="300"><br>
  <sub><b>Figura 36</b> — Coletor – autorização</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Usuário autorizado** | Usuário Protheus de quem está no `MV_XUSREXC`. |
| 2 | **Senha** | Senha desse usuário (oculta). |

### 13.2 Baixar séries no coletor

<p align="center">
  <img src="imagens/37-coletor-baixar.jpg" alt="Coletor baixar" width="300"><br>
  <sub><b>Figura 37</b> — Coletor – baixa: opção e série</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Opção** | 1 = Pedido, 2 = Campanha ou 3 = Série. |
| 2 | **Pedido / Campanha / Série** | Digite ou leia o código. |

<p align="center">
  <img src="imagens/38-coletor-baixar-resumo.jpg" alt="Coletor baixar resumo" width="300"><br>
  <sub><b>Figura 38</b> — Coletor – baixa: resumo</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Cliente** | Cliente/loja encontrado. |
| 2 | **Data** | Data da baixa (data base). Séries já baixadas aparecem em linha separada. |
| 3 | **Confirma** | Sim baixa; Não volta. |

---

## 14. Validações e dúvidas frequentes

| Situação | O que fazer |
|---|---|
| A exclusão não apagou séries de alguns pedidos. | Pedidos FINALIZADO, A EXPEDIR ou CONFERIDO ficam bloqueados. Veja a lista no resumo antes de confirmar. |
| Não consigo excluir o registro "2 EANS DIFERENTES COLETADOS". | Use a rotina específica do coletor para esse registro. |
| Pediu usuário e senha. | Seu usuário não está no `MV_XUSREXC` da filial. Peça a um autorizado ou abra um ticket para a T.I. |
| A baixa mostra "Nao ha series pendentes de baixa". | As séries já foram baixadas. Confira o campo Data Baixa em Visualizar. |
| Baixa por série não encontrou a série. | A busca é pelo número exato e só em séries de pedido. Confira o número e se a série é de pedido (verde). |
| Exc Ped/Campanha não achou o pedido. | A busca filtra o cliente da linha posicionada. Posicione em uma série do mesmo cliente do pedido. |
| A importação de TXT recusou o arquivo inteiro. | Corrija a linha indicada na mensagem e importe de novo. Use um arquivo por nota fiscal. |
| Validar Coleta indicou divergência. | A quantidade coletada não bate com a do pedido. Confira as séries coletadas por produto. |

---

## 15. Mensagens

| Mensagem | Causa |
|---|---|
| Posicione em uma serie com cliente/loja preenchidos. | A linha posicionada não tem cliente/loja. |
| Nenhuma serie encontrada para o pedido/campanha ... do cliente ... | Não há séries daquele pedido ou campanha para o cliente da linha. |
| Nao ha series liberadas para exclusao. | Todas as séries encontradas estão em pedidos bloqueados ou são registros 2 EANS. |
| Nao ha series pendentes de baixa. | Todas as séries encontradas já estão baixadas. |
| Voce nao tem permissao para excluir/baixar series. | O usuário não está no `MV_XUSREXC` da filial. |
| Usuario nao encontrado. / Senha invalida. / Usuario bloqueado. | Falha na autorização por usuário e senha. |
| Usuario sem permissao para excluir/baixar series. | O usuário autorizador informado não está no `MV_XUSREXC`. |
| Serie nao pode ser excluida pois o pedido esta no status ... | Pedido FINALIZADO, A EXPEDIR ou CONFERIDO. |
| Utilizar a rotina especifica do coletor para remover esse registro! | Registro "2 EANS DIFERENTES COLETADOS". |
| Divergencia encontrada entre a quantidade coletada e a quantidade do pedido. | Validar Coleta com quantidade diferente do pedido. |
| PRODUTO NAO CONSTA NO PEDIDO / CLIENTE NAO CORRESPONDE AO PEDIDO | Inclusão de série de pedido com produto ou cliente errado. |
| Quantidade de serie coletada maior que a quantidade do pedido | Mais séries do que a quantidade vendida. |
| Entrada nao registrada para este produto | A série do pedido exige registro prévio na entrada. |
| Necessario coletar apenas a Service Tag para este produto | O produto exige Service Tag. |
| COLETADO PRODUTO / COLETADO CODIGO DE BARRAS / COLETADO CODIGO CLAC | Foi lido o código do produto no lugar da série. |
| S/N COLETADA MAIS DE UMA VEZ | Série repetida na lista da coleta por pedido. |
| Nota fiscal ... PDF da Danfe nao enviado! | Importação TXT de nota sem DANFE na SZ7. |
| Arquivo de series divergente com dados na nota de entrada | Quantidade por produto do TXT diferente da nota. |
| Nenhuma serie encontrada / Series ja baixadas / Pedido(s) bloqueado(s) p/ exclusao | Mensagens equivalentes no coletor. |

---

## 16. Resumo das Regras

| Função / Campo | Finalidade |
|---|---|
| `U_interNumS` (`INTERNUMS.prw`) | Tela principal Consulta Num.serie e menu de ações. |
| `U_vldSZ3` | Validação da inclusão e alteração. |
| `U_XPDSER` | Coleta de séries por pedido (botão Pedido). |
| `U_impSZ3` | Importação de séries de entrada por TXT. |
| `U_SZ3lib` | Validar Coleta do pedido. |
| `U_EXCSZ3` / `U_exGrp` | Excluir série e Exc Grupo. |
| `U_ExSerieZ3` (`EXSERPV.prw`) | Exc Entrada (por NF ou produto da NF). |
| `U_EXSERPV` / `U_EXSERPVC` | Exc Ped/Campanha no Protheus e no coletor. |
| `U_BXSERPV` / `U_BXSERPVC` | Baixar Serie no Protheus e no coletor. |
| `SZ3` | Números de série (`Z3_NUMSER`, `Z3_PRODUTO`, `Z3_PV`, `Z3_DOC`, `Z3_SERIE`, `Z3_CLIFOR`, `Z3_LOJA`, `Z3_DTBAIXA`, `Z3_STATUS`, `Z3_USER`). |
| `SC5` | Pedido: campanha (`C5_XCAMPAN`) e status do armazém (`C5_XSTSARM`). |
| `SZ7` | Notas fiscais recebidas, usadas na importação de TXT. |
| `MV_XUSREXC` | Usuários autorizados por filial. |

---

## 17. Regras de Negócio – Resumo

1. Toda série tem origem **entrada** (nota fiscal) ou **pedido**; nunca as duas.
2. Exc Entrada, Exc Ped/Campanha e Baixar Serie exigem usuário no `MV_XUSREXC` da filial ou autorização com usuário e senha de quem está.
3. Exclusões não apagam séries de pedidos **FINALIZADO**, **A EXPEDIR** ou **CONFERIDO**.
4. Registros **"2 EANS DIFERENTES COLETADOS"** só saem pela rotina específica do coletor e são ignorados na baixa.
5. A baixa grava a data base no campo Data Baixa, em pedidos de qualquer status, e ignora séries já baixadas.
6. A baixa por série considera só registros de pedido e o número exato.
7. No Protheus, exclusão e baixa por pedido/campanha filtram o cliente da linha posicionada; no coletor não há esse filtro.
8. Validar Coleta registra o usuário como responsável pela coleta.
9. A importação de TXT é tudo ou nada: qualquer erro cancela o arquivo inteiro.
10. Toda exclusão e baixa mostra um resumo e pede confirmação antes de executar.

---

[⬅ Voltar ao índice](../../README.md)

<p align="center">
  <img src="../../imagens/logo-lisa.png" alt="Lisa" width="110"><br>
  <sub>Lisa Logística Integrada Sulamericana · Tecnologia da Informação</sub>
</p>
