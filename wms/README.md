<!-- PADRAO-LISA -->
<p align="center">
  <img src="../../imagens/banner-lisa.png" alt="Lisa Logística Integrada Sulamericana — Documentação de Sistemas" width="100%">
</p>

<h1 align="center">Controle de Rolos</h1>
<p align="center"><b>Pré-pedido, separação, aprovação e geração do pedido de rolos</b> · Lisa Logística Integrada Sulamericana</p>

[⬅ Voltar ao índice](../../README.md)

---

## Sumário

- [1. Objetivo](#1-objetivo)
  - [1.1 Objetivo deste manual](#11-objetivo-deste-manual)
  - [1.2 O que é o controle de rolos](#12-o-que-é-o-controle-de-rolos)
  - [1.3 Requisitos de acesso](#13-requisitos-de-acesso)
- [2. Parâmetros de Configuração](#2-parâmetros-de-configuração)
- [3. Status do pré-pedido](#3-status-do-pré-pedido)
- [4. Pre Pedido Rolo (tela principal)](#4-pre-pedido-rolo-tela-principal)
  - [4.1 Tela de pré-pedidos](#41-tela-de-pré-pedidos)
  - [4.2 Outras Ações](#42-outras-ações)
  - [4.3 Visualizar](#43-visualizar)
- [5. Incluir pré-pedido](#5-incluir-pré-pedido)
  - [5.1 Inclusão manual](#51-inclusão-manual)
  - [5.2 Seleção de lote ou variante (F4)](#52-seleção-de-lote-ou-variante-f4)
  - [5.3 Importar TXT](#53-importar-txt)
  - [5.4 Validações na gravação](#54-validações-na-gravação)
- [6. Alterar, Copiar e Excluir](#6-alterar-copiar-e-excluir)
- [7. Separação no Protheus](#7-separação-no-protheus)
  - [7.1 Tela de separação](#71-tela-de-separação)
  - [7.2 Como fazer a leitura](#72-como-fazer-a-leitura)
  - [7.3 Teclas de atalho](#73-teclas-de-atalho)
  - [7.4 Aba Erros](#74-aba-erros)
  - [7.5 Abas Pré-Pedido e Resumo](#75-abas-pré-pedido-e-resumo)
  - [7.6 Limpa separação](#76-limpa-separação)
- [8. Aprovação e geração do pedido](#8-aprovação-e-geração-do-pedido)
- [9. Separação pelo coletor](#9-separação-pelo-coletor)
  - [9.1 Tela inicial](#91-tela-inicial)
  - [9.2 Etiqueta nova (ID)](#92-etiqueta-nova-id)
  - [9.3 Etiqueta antiga (barras)](#93-etiqueta-antiga-barras)
- [10. Aplicativo – Separação Rolos](#10-aplicativo--separação-rolos)
  - [10.1 Abrir o pré-pedido](#101-abrir-o-pré-pedido)
  - [10.2 Tela de separação](#102-tela-de-separação)
  - [10.3 Como separar](#103-como-separar)
  - [10.4 Abas Erros, Pré Pedido e Resumo](#104-abas-erros-pré-pedido-e-resumo)
- [11. Observações](#11-observações)
- [12. Impressão e log](#12-impressão-e-log)
- [13. Acompanhamento no AnnaLisa](#13-acompanhamento-no-annalisa)
- [14. Validações e dúvidas frequentes](#14-validações-e-dúvidas-frequentes)
- [15. Mensagens](#15-mensagens)
- [16. Resumo das Regras](#16-resumo-das-regras)
- [17. Regras de Negócio – Resumo](#17-regras-de-negócio--resumo)

---

## 1. Objetivo

### 1.1 Objetivo deste manual

Este manual orienta os usuários da Lisa Logística Integrada Sulamericana no **controle de rolos de tecido**: do cadastro do pré-pedido do cliente até a geração do pedido de venda, passando pela separação no Protheus, no coletor e no aplicativo.

### 1.2 O que é o controle de rolos

Cada rolo tem uma etiqueta (ID ou código de barras) e fica cadastrado na tabela **SZ5**. O cliente envia um **pré-pedido** (tabela **SZU**) com os produtos e quantidades; o armazém lê os rolos que atendem o pedido (separação, tabela **SZV**) e, depois da aprovação, o sistema gera o pedido de venda e baixa os rolos.

| Etapa | O que acontece | Onde |
|---|---|---|
| Pré-pedido | Cadastro manual ou por arquivo TXT do pedido do cliente. | Pre Pedido Rolo |
| Separação | Leitura dos rolos e do endereço de saída, com conferência contra o solicitado. | Protheus, aplicativo |
| Aprovação | Solicitar, aprovar, reprovar, aguardar NF ou cancelar. | Pre Pedido Rolo, aplicativo |
| Pedido | Geração do pedido de venda (manual ou automática) e baixa dos rolos. | Gerar pedido, job JOBSZU |
| Separação direta | Leitura dos rolos direto no pedido do cliente, sem pré-pedido. | Coletor (SEPROLO) |
| Acompanhamento | Pré-pedidos em aberto e tempo de espera. | AnnaLisa |

### 1.3 Requisitos de acesso

- Acesso ao Protheus pelo SmartClient HTML (navegador), no módulo **WMS – Gestão de Armazenagem (SIGAWMS)**.
- Rotina **Pre Pedido Rolo** liberada no seu usuário.
- Para separar no celular: aplicativo da Lisa com a opção **Separação Rolos**.
- Usuários de cliente (login = cliente + loja) e o módulo **SIGAESP** enxergam apenas os pré-pedidos do próprio cliente, com o menu reduzido.

> As telas do Protheus foram capturadas na base de homologação. As telas do coletor são ilustrativas, com os textos exibidos pela rotina. Dependendo do seu perfil, alguns botões ou rotinas podem não aparecer para você.

**Fonte:** `CONTROLO.PRW` (pré-pedido, separação, aprovação, pedido, impressão e job).

**Acesso:** Protheus › WMS – Gestão de Armazenagem › Pre Pedido Rolo.

**Coletor:** `SEPROLO.PRW` (separação de rolos por pedido do cliente).

**Aplicativo:** API `restPrePedidoRolo.tlpp` (wms/v2).

---

## 2. Parâmetros de Configuração

| Parâmetro / Campo | Conteúdo | Descrição |
|---|---|---|
| `MV_XLOTEZV` | Caractere | Clientes (cliente+loja) que recebem o lote no pedido de venda gerado (só para produtos com rastro por lote). |
| `MV_XNFORZV` | Caractere | Clientes (cliente+loja) que recebem a nota e série de origem do rolo no pedido de venda. |
| `MV_XROLSBF` | Lógico | Quando `.T.`, os endereços sugeridos na impressão do pré-pedido vêm da SBF; senão vêm dos rolos livres da SZ5. Padrão: `.F.` |
| `A1_XRLLTCL` | S/N (cliente) | `S` = lote automático: se o item ficar sem lote, o sistema escolhe um lote que atenda a quantidade inteira. |
| `A1_XENDROL` | S/N (cliente) | `S` = cliente controla endereço: a separação exige o endereço de saída. |

---

## 3. Status do pré-pedido

| Cor | Código | Status | Quando acontece |
|---|---|---|---|
| Vermelho | (vazio) | Enviado | Pré-pedido incluído, importado ou copiado. |
| Laranja | `A` | Alterado | Pré-pedido alterado depois de enviado. |
| Amarelo | `S` | Separando | Primeiro rolo lido na separação. |
| Branco | `W` | Aguardando aprovação | Separação concluída e aprovação solicitada. |
| Marrom | `N` | Aguardando NF | Aprovação aguardando a nota fiscal do cliente. |
| Azul | `P` | Aprovado | Separação aprovada; pronto para gerar o pedido. |
| Preto | `R` | Reprovado | Separação reprovada (com observação). |
| Verde | `G` | Pedido gerado / Concluído | Pedido de venda gerado ou baixa sem pedido. |
| Cinza | `E` | Erro na geração do pedido | A integração do pedido de venda retornou erro. |
| Violeta | `C` | Solicitado cancelamento | Cancelamento solicitado. |

**Fluxo:** Enviado → Separando → Aguardando aprovação → (Aguardando NF) → Aprovado → Pedido gerado. Se a separação for reprovada, o pré-pedido volta a ser separado e a aprovação é solicitada de novo.

---

## 4. Pre Pedido Rolo (tela principal)

### 4.1 Tela de pré-pedidos

Cada linha corresponde a um item (produto) do pré-pedido, por isso o mesmo código aparece em várias linhas.

<p align="center">
  <img src="imagens/01-tela-principal.jpg" alt="Tela principal"><br>
  <sub><b>Figura 1</b> — Tela principal do Pre Pedido Rolo</sub>
</p>

Os números em vermelho identificam cada item da tela. Nas tabelas a seguir, a coluna **Nº** indica o número correspondente.

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Incluir** | Cadastra um novo pré-pedido (capítulo 5). |
| 2 | **Alterar** | Altera o pré-pedido posicionado (capítulo 6). |
| 3 | **Visualizar** | Mostra o pré-pedido sem permitir alteração (item 4.3). |
| 4 | **Outras Ações** | Demais opções da rotina (item 4.2). |
| 5 | **Pesquisar / Filtrar** | Localiza pré-pedidos pelo código, pedido do cliente etc. |
| 6 | **Legenda** | Cor do status do pré-pedido (capítulo 3). |

### 4.2 Outras Ações

<p align="center">
  <img src="imagens/02-outras-acoes.jpg" alt="Outras Ações"><br>
  <sub><b>Figura 2</b> — Menu Outras Ações</sub>
</p>

| Item | Descrição |
|---|---|
| **Importar** | Inclui pré-pedidos a partir de arquivos TXT (item 5.3). |
| **Imprimir / Imprimir Browse** | Impressão padrão do cadastro / da lista. |
| **Copiar** | Cria um novo pré-pedido a partir do posicionado (volta como Enviado e sem observação de armazém). |
| **Separação** | Tela de leitura dos rolos (capítulo 7). |
| **Relatorio Sep / Relatorio Sep PDF** | Relatórios da separação realizada. |
| **Aprovar separacao** | Aprova a separação (capítulo 8). |
| **Aguardar NF** | Coloca o pré-pedido em Aguardando NF (capítulo 8). |
| **Solicitar Cancelamento** | Marca como Solicitado cancelamento (capítulo 8). |
| **Reprovar separacao** | Reprova a separação com observação (capítulo 8). |
| **Solicitar aprovacao** | Envia a separação para aprovação (capítulo 8). |
| **Observações** | Acrescenta texto à observação do armazém (capítulo 11). |
| **Excluir** | Exclui o pré-pedido e as separações (capítulo 6). |
| **Gerar pedido** | Gera o pedido de venda (capítulo 8). |
| **Baixa Sem Pedido** | Conclui sem gerar pedido de venda (capítulo 8). |
| **Impressao pre-pedido PDF** | PDF do pré-pedido para o armazém (capítulo 12). |
| **Log** | Histórico de ações do pré-pedido (capítulo 12). |
| **Limpa separação** | Apaga todas as leituras do pré-pedido (item 7.6). |
| **Retorno Cliente / RetRemessa Cliente** | Rotinas de retorno da integração com o cliente. |

> No SIGAESP (clientes) não aparecem Excluir, Gerar pedido, Baixa Sem Pedido, Log, Limpa separação, Impressão pré-pedido PDF nem as rotinas de retorno da integração.

### 4.3 Visualizar

<p align="center">
  <img src="imagens/03-visualizar.jpg" alt="Visualizar"><br>
  <sub><b>Figura 3</b> — Visualizar pré-pedido</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Cabeçalho** | Código, pedido do cliente, cliente/loja, data, hora, destinatário e transportadora. |
| 2 | **Itens** | Produto do cliente, produto, quantidade, lote, variante, item e número do pedido. |
| 3 | **Saldo Disp** | Saldo disponível do produto/lote/variante. |

<p align="center">
  <img src="imagens/04-visualizar-observacoes.jpg" alt="Observações"><br>
  <sub><b>Figura 4</b> — Campos de observação do cabeçalho</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Observacoes** | Observação geral do pré-pedido (capítulo 11). |
| 2 | **Env Nfe / Env Api** | Controle de envio da nota e da API. |
| 3 | **Dt Alteracao** | Data da última alteração. |

---

## 5. Incluir pré-pedido

### 5.1 Inclusão manual

Clique em **Incluir**. Se o sistema pedir, escolha a filial e confirme em **OK**.

<p align="center">
  <img src="imagens/05-incluir-filial.jpg" alt="Filial"><br>
  <sub><b>Figura 5</b> — Seleção da filial</sub>
</p>

<p align="center">
  <img src="imagens/06-incluir.jpg" alt="Incluir"><br>
  <sub><b>Figura 6</b> — Inclusão do pré-pedido</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Código** | Número do pré-pedido, gerado automaticamente. |
| 2 | **Ped Cliente** | Pedido do cliente (obrigatório). Não pode repetir para o mesmo cliente/loja. |
| 3 | **Cliente / Loja** | Código e loja do cliente (obrigatório). |
| 4 | **Itens** | Produto, quantidade e, se necessário, lote e variante. |
| 5 | **Confirmar** | Grava. "Salvar e Criar Novo" grava e abre outra inclusão. |

Os demais campos do cabeçalho são: Data e Hora (preenchidos pelo sistema), Destinatário, Transportadora, Obs Armazém, Observações, Obs Venda e Dt Alteração.

### 5.2 Seleção de lote ou variante (F4)

Na grade de itens, posicione no campo **Lote** ou **Variante** e pressione **F4**. Abre a tela com os lotes/variantes disponíveis do produto (data, nota, série e quantidade).

- Dê duplo clique na última coluna para marcar as linhas; o total marcado aparece em **Qtd Total**.
- Ao confirmar, a primeira linha marcada preenche o item atual e cada linha adicional cria um novo item do mesmo produto, com a quantidade disponível daquele lote/variante.

> Cliente com lote automático (`A1_XRLLTCL = S`): se o lote ficar em branco, o sistema escolhe um lote que atenda a quantidade inteira. Se nenhum lote atender sozinho, a gravação é bloqueada — diminua a quantidade ou escolha os lotes pelo F4.

### 5.3 Importar TXT

Em **Outras Ações › Importar**, informe o cliente + loja (8 dígitos) e selecione um ou mais arquivos `.txt`. Cada arquivo gera um pré-pedido e, no final, é exibido um log com o resultado de cada arquivo.

| Coluna | Conteúdo |
|---|---|
| 1 | Número do pedido do cliente (o mesmo em todas as linhas) |
| 2 | Código do produto do cliente (Produto x Cliente) |
| 3 | Quantidade |
| 4 | Lote (pode ficar vazio) |
| 5 | Variante (pode ficar vazio) |
| 6 | Destino |

Uma linha por item, colunas separadas por **TAB** ou **ponto e vírgula**. O arquivo é recusado quando tem menos de 6 colunas, produto sem amarração Produto x Cliente, mais de um número de pedido ou falha em alguma validação do item 5.4.

### 5.4 Validações na gravação

| Mensagem | Causa / o que fazer |
|---|---|
| Código em duplicidade | O código do pré-pedido já existe. Acione a T.I. |
| Pedido já existe | O Ped Cliente já foi usado para o cliente/loja. Use outro número. |
| Produto não cadastrado | Produto sem amarração Produto x Cliente. Solicite o cadastro. |
| Lote / Lote-variante / Variante não disponível | Não há rolo livre com esse lote/variante. Informe outro. |
| Saldo indisponível | Quantidade maior que o disponível (rolos livres menos o que está em outros pré-pedidos não concluídos). A mensagem mostra o disponível. |
| Não existe lote | O lote automático não achou um lote que atenda a quantidade inteira. |
| Dados Inválidos | Todos os itens foram deletados; deixe pelo menos uma linha. |

---

## 6. Alterar, Copiar e Excluir

| Ação | Regra |
|---|---|
| **Alterar** | Bloqueado em Separando, Aguardando aprovação, Aprovado, Pedido gerado e Erro. Não deixa deletar item que já tem rolos separados. Após gravar, o status vai para **Alterado**. |
| **Copiar** | Novo pré-pedido com os mesmos dados; informe um novo Ped Cliente. Começa como Enviado e sem observação de armazém. |
| **Excluir** | Permitido em Enviado, Alterado, Reprovado, Aprovado, Erro e Solicitado cancelamento. Apaga também as separações e os erros; os rolos voltam a ficar livres. |

---

## 7. Separação no Protheus

### 7.1 Tela de separação

Posicione no pré-pedido e use **Outras Ações › Separação**.

<p align="center">
  <img src="imagens/07-separacao.jpg" alt="Separação"><br>
  <sub><b>Figura 7</b> — Separação de rolos – aba Separação</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Cabeçalho** | Código, pedido do cliente, cliente/loja e observação do armazém. |
| 2 | **Abas** | Separação, Erros, Pré-Pedido e Resumo. F11 troca de aba. |
| 3 | **Grade** | Rolos lidos: item, quantidade, produto, lote, rolo, variante, ID e endereço. |
| 4 | **PRODUTO** | Campo de leitura da etiqueta do rolo. |
| 5 | **Contador** | Total de rolos coletados e de leituras com erro. |
| 6 | **ENDEREÇO** | Endereço de saída (habilitado só para clientes com `A1_XENDROL = S`). |

### 7.2 Como fazer a leitura

1. Se o cliente controla endereço, leia o endereço no campo **ENDEREÇO** (na etiqueta com ID o endereço do rolo é trazido automaticamente).
2. Leia a etiqueta no campo **PRODUTO**. São aceitas a etiqueta com ID e a de barras no formato `PRODUTO-ROLO-QUANTIDADE`.
3. Leitura aceita: o rolo entra na aba Separação e o pré-pedido passa para **Separando**. Leitura recusada: vai para a aba Erros com o motivo.
4. O campo é limpo e o cursor volta para a próxima leitura.

> Com status Aguardando aprovação, Aprovado, Pedido gerado ou Erro a tela abre só para consulta: os campos de leitura ficam desabilitados e F10/F11/F12 não funcionam.

### 7.3 Teclas de atalho

| Tecla | Função |
|---|---|
| **F10** | Deleta todas as separações do produto/lote/variante da linha posicionada. |
| **F11** | Troca de aba. |
| **F12** | Deleta a separação (rolo) da linha posicionada. |

Ao deletar uma separação, o rolo volta a ficar livre.

### 7.4 Aba Erros

<p align="center">
  <img src="imagens/08-separacao-erros.jpg" alt="Erros"><br>
  <sub><b>Figura 8</b> — Aba Erros</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Aba Erros** | Leituras recusadas. |
| 2 | **Erro** | Motivo da recusa (lista no capítulo 15). |

### 7.5 Abas Pré-Pedido e Resumo

<p align="center">
  <img src="imagens/09-separacao-pre-pedido.jpg" alt="Pré-Pedido"><br>
  <sub><b>Figura 9</b> — Aba Pré-Pedido</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Aba Pré-Pedido** | Itens solicitados pelo cliente. |
| 2 | **Itens** | Item, quantidade, produto, descrição, lote e variante. |

<p align="center">
  <img src="imagens/10-separacao-resumo.jpg" alt="Resumo"><br>
  <sub><b>Figura 10</b> — Aba Resumo</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Aba Resumo** | Coletado x solicitado por produto/lote/variante. |
| 2 | **Legenda** | Verde: coletado atende o solicitado. Vermelho: falta. |
| 3 | **Quantidades** | Coletado, Solicitado, Diferença (coletado − solicitado) e quantidade de rolos. |
| 4 | **TOTAL** | Total do pré-pedido. |

No SIGAESP a tela abre direto na aba Resumo, apenas para consulta.

### 7.6 Limpa separação

**Outras Ações › Limpa separação** apaga todas as leituras e erros do pré-pedido, após confirmação. Só com status **Separando**.

---

## 8. Aprovação e geração do pedido

| Ação | Status permitido | Resultado |
|---|---|---|
| **Solicitar aprovação** | Separando, Alterado, Aguardando aprovação, Reprovado | Aguardando aprovação (`W`) |
| **Aguardar NF** | Aguardando aprovação | Aguardando NF (`N`) |
| **Aprovar separação** | Aguardando aprovação, Aguardando NF | Aprovado (`P`) e envio do pedido |
| **Reprovar separação** | Aguardando aprovação, Aguardando NF, Aprovado | Reprovado (`R`) |
| **Gerar pedido** | Aprovado, Erro | Pedido gerado (`G`) ou Erro (`E`) |
| **Baixa Sem Pedido** | Aprovado, Erro, Aguardando aprovação, Aguardando NF | Pedido gerado (`G`) |
| **Solicitar cancelamento** | Todos, exceto Pedido gerado e Aprovado | Solicitado cancelamento (`C`) |

- **Aprovar:** usuário interno aprova e o sistema já tenta gerar o pedido. Usuário de cliente precisa importar a Danfe/XML da NF-e; só depois o status vai para Aprovado e o pedido é enviado.
- **Reprovar:** a observação informada é acrescentada às Observações do pré-pedido.
- **Gerar pedido:** agrupa os rolos por produto, lote e endereço. Com a NF-e do cliente importada, usa dela destinatário, transportadora, volumes, pesos e valor. Sucesso: "Pedido enviado com sucesso", status Pedido gerado e baixa dos rolos. Falha: status Erro; corrija e gere de novo.
- **Baixa Sem Pedido:** pede confirmação e a digitação da palavra `CONFIRMA`. **Irreversível**; exige separação registrada.

> Pré-pedidos **Aprovados** também são processados automaticamente pelo job **JOBSZU**, que gera os pedidos sem intervenção do usuário.

---

## 9. Separação pelo coletor

No coletor (terminal RF), no **SIGAWMS**, a opção de separação de rolos (`SEPROLO`) separa os rolos **direto para o pedido do cliente**.

> A leitura do coletor vincula o rolo ao pedido do cliente e **não aparece** na aba Separação do pré-pedido. Para separar um pré-pedido com conferência (Erros e Resumo), use o Protheus (capítulo 7) ou o aplicativo (capítulo 10).

> As telas do coletor abaixo são ilustrativas, com os textos exibidos pela rotina.

### 9.1 Tela inicial

<p align="center">
  <img src="imagens/11-coletor-inicial.jpg" alt="Coletor inicial" width="300"><br>
  <sub><b>Figura 11</b> — Coletor – tela inicial</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Cliente+Loja** | Código do cliente com a loja (8 dígitos). |
| 2 | **Pedido Cli** | Número do pedido do cliente. |
| 3 | **Etiqueta nova** | `S` = etiqueta com ID; `N` = etiqueta de barras `PRODUTO-ROLO-QUANTIDADE`. |

- Pedido com rolos já lidos e não faturado: "Pedido ja existe?" — Continuar ou Sair.
- Pedido já baixado: "Pedido ja baixado!" e a rotina é encerrada.
- **ESC** na tela inicial sai da rotina.

### 9.2 Etiqueta nova (ID)

<p align="center">
  <img src="imagens/12-coletor-etiqueta.jpg" alt="Etiqueta" width="300"><br>
  <sub><b>Figura 12</b> — Coletor – leitura da etiqueta</sub>
</p>

<p align="center">
  <img src="imagens/13-coletor-coletado.jpg" alt="Coletado" width="300"><br>
  <sub><b>Figura 13</b> — Coletor – rolo coletado</sub>
</p>

1. Leia a etiqueta no campo **Etiqueta**. O coletor mostra `<--Coletado-->` e o rolo já fica vinculado ao pedido do cliente.
2. Repita para cada rolo.
3. Para terminar, **ESC** e Sim em "Finalizar?".

<p align="center">
  <img src="imagens/14-coletor-erro.jpg" alt="Erro" width="300"><br>
  <sub><b>Figura 14</b> — Coletor – erro na leitura</sub>
</p>

<p align="center">
  <img src="imagens/15-coletor-consulta.jpg" alt="Consulta" width="300"><br>
  <sub><b>Figura 15</b> — Coletor – consulta dos coletados (CTRL+Q)</sub>
</p>

<p align="center">
  <img src="imagens/16-coletor-finalizar.jpg" alt="Finalizar" width="300"><br>
  <sub><b>Figura 16</b> — Coletor – finalizar</sub>
</p>

### 9.3 Etiqueta antiga (barras)

<p align="center">
  <img src="imagens/17-coletor-produto.jpg" alt="Produto" width="300"><br>
  <sub><b>Figura 17</b> — Coletor – informar o produto</sub>
</p>

<p align="center">
  <img src="imagens/18-coletor-separar.jpg" alt="Separar" width="300"><br>
  <sub><b>Figura 18</b> — Coletor – leitura dos rolos do produto</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Separar** | Produto em separação. |
| 2 | **Quantidade** | Quantidade já coletada do produto. |
| 3 | **Etiqueta** | Etiqueta de barras lida (`PRODUTO-ROLO-QUANTIDADE`). |

1. Informe ou leia o produto.
2. Leia as etiquetas dos rolos desse produto.
3. Terminou o produto: **ESC** e "Fim produto" ("Abandona Rotina" sai sem gravar nada).
4. Informe o próximo produto e repita. Para encerrar, **ESC** na tela "Produto" e Sim em "Finalizar?".
5. **Gera pedido** grava: os rolos são vinculados ao pedido do cliente e aparece "SEPARACAO FINALIZADA!". **Cancela** descarta as leituras.

<p align="center">
  <img src="imagens/19-coletor-fim-produto.jpg" alt="Fim produto" width="300"><br>
  <sub><b>Figura 19</b> — Coletor – fim do produto</sub>
</p>

<p align="center">
  <img src="imagens/20-coletor-quantidade-invalida.jpg" alt="Quantidade inválida" width="300"><br>
  <sub><b>Figura 20</b> — Coletor – quantidade inválida</sub>
</p>

<p align="center">
  <img src="imagens/21-coletor-gera-pedido.jpg" alt="Gera pedido" width="300"><br>
  <sub><b>Figura 21</b> — Coletor – gravar a separação</sub>
</p>

<p align="center">
  <img src="imagens/22-coletor-finalizada.jpg" alt="Finalizada" width="300"><br>
  <sub><b>Figura 22</b> — Coletor – separação finalizada</sub>
</p>

> No modo de etiqueta antiga nada é gravado até "Gera pedido". Se a rotina for abandonada, as leituras são perdidas.

---

## 10. Aplicativo – Separação Rolos

No aplicativo da Lisa a separação dos pré-pedidos fica na opção **Separação Rolos**. O aplicativo usa os mesmos pré-pedidos do Protheus: o que é lido no aplicativo aparece na tela de Separação (capítulo 7) e vice-versa, com as mesmas validações.

### 10.1 Abrir o pré-pedido

<p align="center">
  <img src="imagens/23-app-menu.jpg" alt="Menu" width="260"><br>
  <sub><b>Figura 23</b> — Aplicativo – menu</sub>
</p>

<p align="center">
  <img src="imagens/24-app-parametros.jpg" alt="Parâmetros" width="260"><br>
  <sub><b>Figura 24</b> — Aplicativo – parâmetros de busca</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Emissão inicial / final** | Período de emissão dos pré-pedidos. |
| 2 | **Código+loja do Cliente** | Cliente dos pré-pedidos. |
| 3 | **Pré Pedido (opcional)** | Número de um pré-pedido específico. |
| 4 | **Apenas pendentes** | Traz só os pré-pedidos ainda não concluídos. |
| 5 | **OK** | Executa a busca. |

<p align="center">
  <img src="imagens/25-app-lista.jpg" alt="Lista" width="260"><br>
  <sub><b>Figura 25</b> — Aplicativo – pré-pedidos encontrados</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Cartão** | Pré-pedido, cliente, destinatário, pedido do cliente, data e transportadora. Toque para abrir. |
| 2 | **Bolinha** | Cor do status (capítulo 3). |

### 10.2 Tela de separação

<p align="center">
  <img src="imagens/26-app-separacao.jpg" alt="Separação" width="260"><br>
  <sub><b>Figura 26</b> — Aplicativo – separação, aba Separado</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Concluir** | Termina a separação e envia para aprovação (Aguardando aprovação). |
| 2 | **Selecionar** | Abre a busca para escolher outro pré-pedido. |
| 3 | **Contador** | Pré-pedido e quantidade de rolos separados e de erros. |
| 4 | **Dados** | Pedido do cliente, cliente, transportadora, destino e observações. |
| 5 | **Abas** | Separado, Erros, Pré Pedido e Resumo. |
| 6 | **Rolo separado** | Produto, descrição, lote, variante, rolo, ID, quantidade e endereço. |
| 7 | **Id** | Leitura da etiqueta do rolo. |
| 8 | **Endereço** | Endereço de saída do rolo. |

### 10.3 Como separar

1. Abra o pré-pedido (item 10.1).
2. Se o cliente controla endereço, leia o endereço no campo **Endereço**.
3. Leia a etiqueta no campo **Id**. Leitura aceita: o rolo entra em Separado e o contador aumenta. Recusada: vai para Erros com o motivo.
4. Repita para todos os rolos, conferindo o **Resumo**.
5. Com o resumo completo, toque em **Concluir**.

> Não é possível separar pré-pedidos Aguardando aprovação, Aprovados, com Pedido gerado ou com Erro. Para corrigir uma separação concluída, a aprovação precisa ser reprovada.

### 10.4 Abas Erros, Pré Pedido e Resumo

<p align="center">
  <img src="imagens/27-app-erros.jpg" alt="Erros" width="260"><br>
  <sub><b>Figura 27</b> — Aplicativo – aba Erros</sub>
</p>

<p align="center">
  <img src="imagens/28-app-pre-pedido.jpg" alt="Pré Pedido" width="260"><br>
  <sub><b>Figura 28</b> — Aplicativo – aba Pré Pedido</sub>
</p>

<p align="center">
  <img src="imagens/29-app-resumo.jpg" alt="Resumo" width="260"><br>
  <sub><b>Figura 29</b> — Aplicativo – aba Resumo</sub>
</p>

| Aba | Descrição |
|---|---|
| **Erros** | Leituras recusadas e o motivo de cada uma. |
| **Pré Pedido** | Itens solicitados: produto, quantidade, lote, variante e endereços sugeridos com a quantidade em cada um. |
| **Resumo** | Solicitado x coletado por produto/lote/variante, diferença e quantidade de rolos. Verde quando atende; vermelho quando falta. |

---

## 11. Observações

O texto novo é sempre acrescentado ao que já existe.

| Campo | Uso |
|---|---|
| **Observações** (`ZU_OBS`) | Usada pelo cliente no SIGAESP e pela reprovação da separação. |
| **Obs Armazém** (`ZU_OBSSEP`) | Usada pela equipe interna em Outras Ações › Observações. Aparece no cabeçalho da Separação. |

---

## 12. Impressão e log

**Impressao pre-pedido PDF:** informe a faixa de códigos e o cliente e clique em **Ok**.

<p align="center">
  <img src="imagens/30-impressao-parametros.jpg" alt="Parâmetros da impressão" width="420"><br>
  <sub><b>Figura 30</b> — Parâmetros da impressão</sub>
</p>

Escolha a pasta de destino e clique em **Salvar**. É gerado um PDF por pré-pedido.

<p align="center">
  <img src="imagens/31-impressao-destino.jpg" alt="Destino" width="420"><br>
  <sub><b>Figura 31</b> — Destino do arquivo PDF</sub>
</p>

O PDF traz o código do pré-pedido com código de barras, data, observações, pedido do cliente, destino e transportadora. Nos itens: produto, descrição, lote, variante e quantidade, com até 8 endereços sugeridos onde há rolos livres. Até 20 itens por página.

**Log:** mostra o histórico do pré-pedido com data, hora e ação (inclusão, alteração, status, geração do pedido, erros e baixa sem pedido).

---

## 13. Acompanhamento no AnnaLisa

No AnnaLisa, menu **Separação › Controle de Rolos**, ficam os pré-pedidos em aberto por cliente, destino e transportadora, com o tempo de espera.

<p align="center">
  <img src="imagens/32-annalisa.jpg" alt="AnnaLisa"><br>
  <sub><b>Figura 32</b> — Painel Controle de Rolos no AnnaLisa</sub>
</p>

- **Filtros:** filial e status (padrão Aguardando aprovação), últimos 90 dias.
- **Resumo:** pré-pedidos, aguardando aprovação, em alerta (≥ 3 dias), clientes, transportadoras, destinos, mais antigo e críticos (≥ 7 dias). Clique em um cartão para filtrar a fila.
- **Fila:** por pré-pedido, cliente ou transportadora, com busca e ordenação. Clique para ver os detalhes.
- A coluna **Aguarda** mostra há quantos dias o pré-pedido está parado; a tela se atualiza sozinha.

---

## 14. Validações e dúvidas frequentes

| Situação | O que fazer |
|---|---|
| Não consigo alterar o pré-pedido. | Status Separando, Aguardando aprovação, Aprovado, Pedido gerado ou Erro bloqueiam a alteração. |
| Não consigo deletar um item na alteração. | O item já tem rolos separados. Delete a separação (F10/F12) antes. |
| A tela de separação abriu só para consulta. | O pré-pedido já está em aprovação, aprovado, gerado ou com erro. Reprove para separar de novo. |
| O rolo lido no coletor não aparece no pré-pedido. | O coletor separa direto no pedido do cliente, sem pré-pedido. Use o Protheus ou o aplicativo. |
| Gerar pedido deu Erro. | Corrija o problema indicado na mensagem e use Gerar pedido de novo (status Erro é aceito). |
| O cliente não consegue aprovar. | É obrigatório importar a Danfe/XML da NF-e antes. |
| A importação de TXT recusou o arquivo. | Veja o motivo no log; use um arquivo por pedido, com 6 colunas. |

---

## 15. Mensagens

| Mensagem | Causa |
|---|---|
| PRODUTO NAO EXISTE NO PEDIDO | O produto do rolo não está no pré-pedido. |
| LOTE OU VARIANTE NAO EXISTE NO PEDIDO | Lote/variante do rolo diferente do solicitado. |
| ETIQUETA UTILIZADA NO PRE-PEDIDO / NO PEDIDO | O rolo já está em outro pré-pedido ou pedido. |
| ROLO COM STATUS BLOQUEADO OU AVARIA | Rolo bloqueado ou avariado. |
| ROLO NAO DISPONIVEL / ETIQUETA NAO LOCALIZADA | Etiqueta de barras sem rolo livre ou não encontrada. |
| ENDERECO NAO INFORMADO / INEXISTENTE / BLOQUEADO | Problema com o endereço lido. |
| ENDERECO SEM SALDO / NAO HA SALDO SUFICIENTE | O endereço não tem saldo do produto/lote para o rolo. |
| Saldo indisponível | Quantidade maior que o disponível na inclusão/alteração. |
| Status não permite ... | A ação não é permitida no status atual (capítulo 8). |
| ETIQUETA N ENCONTRADA! / ETIQUETA JA USADA! / ETI N DO CLIENTE! | Coletor, etiqueta com ID. |
| Produto inválido! / PRODUTO ERRADO! / QUANTIDADE INVALIDA! | Coletor, etiqueta de barras. |
| Pedido ja existe? / Pedido ja baixado! | Coletor, tela inicial. |
| Status do Pre Pedido nao permite separacao | Aplicativo: pré-pedido já concluído ou aprovado. |
| Status do Pre Pedido nao permite solicitar a aprovacao | Aplicativo: Concluir fora dos status permitidos. |

---

## 16. Resumo das Regras

| Função / Tabela | Finalidade |
|---|---|
| `U_CONTROLO` (`CONTROLO.PRW`) | Tela principal Pre Pedido Rolo e menu de ações. |
| `U_impSZU` | Importação de pré-pedidos por TXT. |
| `U_roloTsep` / `U_prcSrolo` | Tela de separação e processamento da leitura. |
| `U_delSepZV` / `U_SZVlmp` | Exclusão de separação e Limpa separação. |
| `U_soliSZU` / `U_aproSZU` / `U_reProSZU` / `U_agnfSZU` / `U_cancSZU` | Solicitar, aprovar, reprovar, aguardar NF e cancelar. |
| `U_pedSZV` / `U_sPedSZV` / `U_BXROLOS` | Gerar pedido, baixa sem pedido e baixa dos rolos. |
| `U_JOBSZU` | Job que gera os pedidos dos pré-pedidos aprovados. |
| `U_SZUimpre` / `U_SZUlog` | Impressão em PDF e log. |
| `SEPROLO.PRW` | Separação no coletor. |
| `restPrePedidoRolo.tlpp` | API do aplicativo (wms/v2). |
| `SZU` | Pré-pedido (cabeçalho e itens). |
| `SZV` | Rolos separados do pré-pedido. |
| `SZW` | Erros de leitura. |
| `SZ5` | Cadastro dos rolos (ID, rolo, lote, variante, endereço, pedido). |
| `ZZ8` | Log do pré-pedido. |

---

## 17. Regras de Negócio – Resumo

1. O pedido do cliente não pode se repetir para o mesmo cliente/loja.
2. Todo produto precisa de amarração Produto x Cliente (SA7).
3. A quantidade pedida não pode passar do disponível: rolos livres menos o que está em outros pré-pedidos não concluídos.
4. Um rolo só pode estar em um pré-pedido ou pedido; rolos bloqueados ou avariados não são aceitos.
5. Com status Aguardando aprovação, Aprovado, Pedido gerado ou Erro não é possível separar nem alterar.
6. Toda leitura recusada fica registrada na aba Erros com o motivo.
7. Usuário de cliente só aprova depois de importar a Danfe/XML da NF-e.
8. Pré-pedidos aprovados geram o pedido automaticamente pelo job JOBSZU.
9. Baixa Sem Pedido é irreversível e exige digitar `CONFIRMA`.
10. Excluir o pré-pedido ou uma separação libera os rolos para outro pedido.

---

[⬅ Voltar ao índice](../../README.md)

<p align="center">
  <img src="../../imagens/logo-lisa.png" alt="Lisa" width="110"><br>
  <sub>Lisa Logística Integrada Sulamericana · Tecnologia da Informação</sub>
</p>
