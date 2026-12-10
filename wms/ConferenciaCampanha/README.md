<!-- PADRAO-LISA -->
<p align="center">
  <img src="../../imagens/banner-lisa.png" alt="Lisa Logística Integrada Sulamericana — Documentação de Sistemas" width="100%">
</p>

<h1 align="center">Conferência por Campanha</h1>
<p align="center"><b>WMS · Coletor</b> · Lisa Logística Integrada Sulamericana</p>

[⬅ Voltar ao índice](../../README.md)

---

## Sumário

- [1. Objetivo](#1-objetivo)
  - [1.1 Objetivo deste manual](#11-objetivo-deste-manual)
  - [1.2 O que é a conferência por campanha](#12-o-que-é-a-conferência-por-campanha)
  - [1.3 Requisitos de acesso](#13-requisitos-de-acesso)
- [2. Parâmetros de Configuração](#2-parâmetros-de-configuração)
- [3. Processo de conferência](#3-processo-de-conferência)
- [4. Conferência com números de série](#4-conferência-com-números-de-série)
- [5. Registro, escolha do pedido e etiqueta](#5-registro-escolha-do-pedido-e-etiqueta)
- [6. Conferência por pedido](#6-conferência-por-pedido)
- [7. Consulta dos últimos conferidos](#7-consulta-dos-últimos-conferidos)
- [8. Teclas de atalho](#8-teclas-de-atalho)
- [9. Mensagens da conferência](#9-mensagens-da-conferência)
- [10. Informações adicionais](#10-informações-adicionais)
- [11. Resumo das Regras](#11-resumo-das-regras)
- [12. Regras de Negócio – Resumo](#12-regras-de-negócio--resumo)

---

## 1. Objetivo

### 1.1 Objetivo deste manual

Orientar o conferente no uso da rotina **Conferência por Campanha** no coletor e registrar as regras, parâmetros e mensagens da rotina para a T.I. e os key users.

### 1.2 O que é a conferência por campanha

A rotina confere, unidade por unidade, os produtos já separados (apanhe finalizado) dos pedidos de uma campanha. O conferente informa a campanha e vai lendo os produtos: a cada leitura o sistema escolhe sozinho o pedido que recebe a unidade, registra a conferência, grava o número de série (quando o produto exige) e imprime a etiqueta do volume.

> ATENÇÃO → Só entram na conferência pedidos com apanhe finalizado, sem romaneio e sem pendência de cliente.

### 1.3 Requisitos de acesso

- **Fonte:** `CONFCAMPANHA.tlpp` (`U_CONFCAMPANHA`)
- **Acesso:** menu do coletor (WMS)
- **Coletor:** terminal RF

---

## 2. Parâmetros de Configuração

| Parâmetro | Conteúdo | Descrição |
|---|---|---|
| `MV_XCHINPD` | Lógico (padrão `.F.`) | Quando `.T.`, a rotina sempre pede o número do pedido (conferência por pedido) e não mostra a tela de cliente e campanha |
| `MV_XCHINSR` | Lógico (padrão `.T.`) | Indica se deve coletar número de série / IMEI na conferência |
| `MV_XSNCLIA` | Código do cliente e loja | Clientes que não coletam série no apanhe, apenas na conferência (a série é pedida mesmo com `MV_XCHINSR` desligado) |
| `MV_XDIASSN` | Numérico (padrão `3`) | Quantidade de dias em que uma série já registrada (sem nota fiscal e sem baixa) bloqueia uma nova coleta da mesma série |

### Campos de cadastro utilizados

| Campo | Tabela | Descrição |
|---|---|---|
| `B1_CODBAR` | Produto | Código de barras aceito na leitura do produto |
| `B1_CODCLAC` | Produto | Código alternativo (CLAC) aceito na leitura do produto |
| `B1_XNUMSER` | Produto | `S` = produto exige coleta de número de série |
| `B1_XEMAI` | Produto | `1` = produto com IMEI (coleta IMEI 1 e IMEI 2) |
| `B1_XINISER` | Produto | Início (2 primeiros caracteres) obrigatório do número de série |
| `B1_XQTDSER` | Produto | Quantidade de caracteres do número de série (`0` = não valida) |
| — | Produto x Cliente (SA7) | Amarração obrigatória do produto com o cliente |
| `A1_XINIPRO` | Cliente | Prefixo do código do produto para leitura do padrão Electrolux (31 caracteres) |
| `ZA3_CODFOR` / `ZA3_CODCLI` | Produto x Fornecedor (ZA3) | Código do produto no fornecedor e código do produto do cliente, usados na leitura do padrão Electrolux |
| `C5_XCAMPAN` | Pedido | Campanha do pedido |
| `C5_XPENCLI` | Pedido | Pendência de cliente: pedido com pendência não entra na conferência |
| `ZH_PRIORID` | Campanhas (SZH) | Prioridade da campanha na escolha do pedido |

---

## 3. Processo de conferência

### Fluxo

```text
Informar cliente/loja e campanha
       ↓
Informar local da etiqueta
       ↓
Ler o produto  ←──────────────┐
       ↓                      │
Ler série / IMEI (se exigir)  │
       ↓                      │
Sistema escolhe o pedido,     │
registra e imprime etiqueta ──┘
```

Acesse a rotina **Conferência por Campanha** no coletor e informe o cliente e a campanha:

<p align="center">
  <img src="imagens/01-cliente-campanha.jpg" alt="Cliente e campanha" width="300"><br>
  <sub><b>Figura 1</b> — Cliente e campanha</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Cliente + Loja** | Código do cliente seguido da loja, sem espaço (ex.: `000123` + `01` = `00012301`). Em branco, a rotina passa para a [conferência por pedido](#6-conferência-por-pedido). |
| 2 | **Campanha** | Código da campanha. Obrigatório: em branco a rotina é encerrada. |

Informe o local de impressão da etiqueta:

<p align="center">
  <img src="imagens/02-local-etiqueta.jpg" alt="Local da etiqueta" width="300"><br>
  <sub><b>Figura 2</b> — Local da etiqueta</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Local ETIQUETA** | Código da fila de impressão da etiqueta (2 caracteres). Em branco, a conferência é registrada mas nenhuma etiqueta é impressa (mensagem **Finalizado!** a cada unidade). |

Leia o código de barras do produto:

<p align="center">
  <img src="imagens/03-produto.jpg" alt="Leitura do produto" width="300"><br>
  <sub><b>Figura 3</b> — Leitura do produto</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Qtd Pendente** | Quantidade de unidades da campanha que ainda faltam conferir. Atualiza a cada leitura; quando chega a zero, a campanha está toda conferida. |
| 2 | **Produto** | Código de barras lido. |

#### Leituras aceitas no campo Produto

| Leitura | Como funciona |
|---|---|
| Código de barras (EAN) | Localiza pelo `B1_CODBAR` |
| Código CLAC | Localiza pelo `B1_CODCLAC`, quando não achar pelo código de barras |
| Padrão Electrolux (31 caracteres) | Localiza o produto pelo código do fornecedor (cadastro ZA3) e já usa a leitura como número de série – ver [Série Electrolux](#série-electrolux-leitura-composta) |
| QR Code | O campo aceita até 130 caracteres |

O produto precisa ter amarração **Produto x Cliente** com o cliente informado. Quando dois produtos do mesmo cliente têm o mesmo código de barras, o sistema tenta os dois e usa o primeiro que encontrar pedido.

---

## 4. Conferência com números de série

### Quando a série é solicitada

O número de série é solicitado após a leitura do produto quando:

- o parâmetro `MV_XCHINSR` está ativo **ou** o cliente está no parâmetro `MV_XSNCLIA`; **e**
- o produto exige série (`B1_XNUMSER = S`) ou IMEI (`B1_XEMAI = 1`).

### Tipos de coleta

| Tipo | Quando | Tela |
|---|---|---|
| Número de série | Produto com `B1_XNUMSER = S` | `Num Serie` (Figura 4) |
| IMEI | Produto com `B1_XEMAI = 1` | `IMEI 1` e `IMEI 2` (Figura 5) |
| Padrão Electrolux | Leitura de 31 caracteres no campo Produto | A própria leitura do produto já é usada como série |

<p align="center">
  <img src="imagens/04-num-serie.jpg" alt="Número de série" width="300"><br>
  <sub><b>Figura 4</b> — Número de série</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Num Serie** | Leia a etiqueta de número de série da unidade. `ESC` desiste da unidade e volta para a leitura do produto, sem registrar nada. |

<p align="center">
  <img src="imagens/05-imei.jpg" alt="IMEI" width="300"><br>
  <sub><b>Figura 5</b> — IMEI 1 e IMEI 2</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **IMEI 1** | Obrigatório. É o IMEI validado quanto à quantidade de caracteres e à duplicidade. |
| 2 | **IMEI 2** | Validado quanto a **COLETADO PRODUTO** e **INICIO INVALIDO**. Quando o produto tem `B1_XINISER`, o IMEI 2 também precisa ser informado. |

> ATENÇÃO → Na tela de IMEI o `ESC` não cancela a unidade: com o IMEI 1 em branco é apresentada a mensagem **INFORME IMEI** e a tela é pedida de novo.

### Série Electrolux (leitura composta)

Para clientes do padrão Electrolux (cliente com `A1_XINIPRO` preenchido), a etiqueta do produto traz um código de **31 caracteres** que já é o número de série completo e contém o código do produto do fornecedor. Com uma única leitura no campo `Produto`, o sistema identifica o produto e registra a série.

| Etapa | O que o sistema faz |
|---|---|
| 1. Leitura | O conferente lê a etiqueta (31 caracteres) no campo Produto |
| 2. Código do fornecedor | Extrai as **posições 11 a 19** (9 caracteres) da leitura |
| 3. Produto x Fornecedor | Busca no cadastro ZA3 pelo cliente + loja + CNPJ do cliente + código do fornecedor e obtém o `ZA3_CODCLI` |
| 4. Produto Protheus | Monta o código `A1_XINIPRO + ZA3_CODCLI` e localiza o produto (precisa ter `B1_CODBAR`) |
| 5. Série | Guarda a leitura inteira como número de série e segue a conferência pelo código de barras do produto |

> ATENÇÃO → A tela de série não é apresentada. Se a série lida falhar em alguma validação, a mensagem é apresentada e o coletor volta para a leitura do produto (a série **não** é pedida manualmente). Por isso, se o produto tiver `B1_XQTDSER` cadastrado, ele deve ser 31.

### Validações da série

| Validação | Mensagem |
|---|---|
| Série não informada | **INFORME S/N** / **INFORME IMEI** |
| Foi lido o código do produto ou o código de barras no lugar da série | **COLETADO PRODUTO** |
| Série não começa com o início cadastrado (`B1_XINISER`) | **INICIO INVALIDO** |
| Quantidade de caracteres diferente da cadastrada (`B1_XQTDSER`) | **QTD CARACTERES** |
| Série registrada sem nota fiscal e sem baixa, há menos dias que o `MV_XDIASSN` | **Serie ja registrada** |

---

## 5. Registro, escolha do pedido e etiqueta

Com o produto e a série aceitos, o sistema escolhe o pedido, registra a conferência da unidade e imprime a etiqueta:

<p align="center">
  <img src="imagens/06-imprimindo.jpg" alt="Imprimindo etiqueta" width="300"><br>
  <sub><b>Figura 6</b> — Impressão da etiqueta</sub>
</p>

Em seguida o coletor volta para a leitura do próximo produto (Figura 3), com a `Qtd Pendente` atualizada.

### Como o pedido é escolhido

O pedido precisa atender a todas as condições:

- pertence à campanha informada (ou é o pedido informado, na conferência por pedido);
- tem tarefa de conferência pendente do produto lido;
- teve o apanhe (separação) finalizado;
- não está em romaneio;
- não está com pendência de cliente (`C5_XPENCLI`).

Quando há mais de um pedido possível, a ordem é:

1. **Data de emissão** do pedido, do mais antigo para o mais novo;
2. **Prioridade** da campanha (`ZH_PRIORID`, maior primeiro);
3. **Código da campanha**.

Quando o pedido recebe a última unidade pendente do produto, a tarefa de conferência do item é finalizada e o status do pedido é atualizado. A série é gravada no cadastro de números de série vinculada ao pedido.

> ATENÇÃO → Se dois coletores lerem o mesmo produto ao mesmo tempo, o registro é reservado para um deles. Se a quantidade já tiver sido completada pelo outro, aparece **N encontrado ped**: basta ler o produto de novo.

### Volume da etiqueta

O volume impresso é a quantidade que ainda falta conferir do pedido **mais 1**, calculado no momento da conferência. Por isso a numeração é decrescente:

| Pedido com 3 unidades | Falta conferir depois da leitura | Volume na etiqueta |
|---|---|---|
| 1ª unidade conferida | 2 | 3 |
| 2ª unidade conferida | 1 | 2 |
| 3ª unidade conferida | 0 | 1 |

A etiqueta leva também o pedido, o código do produto e parte do número de série (do 3º ao 10º caractere), quando houver.

### Alertas

Qualquer validação que falhe é apresentada em um alerta no coletor:

<p align="center">
  <img src="imagens/07-alerta.jpg" alt="Alerta" width="300"><br>
  <sub><b>Figura 7</b> — Exemplo de alerta</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Mensagem** | Motivo do alerta. Veja o que fazer em [Mensagens da conferência](#9-mensagens-da-conferência). |

---

## 6. Conferência por pedido

A rotina confere um pedido específico quando o **Cliente + Loja** fica em branco na Figura 1 ou quando o parâmetro `MV_XCHINPD` está ativo (nesse caso a Figura 1 não aparece e a rotina começa pelo local da etiqueta).

A cada produto, o coletor pede primeiro o pedido:

<p align="center">
  <img src="imagens/08-pedido.jpg" alt="Pedido" width="300"><br>
  <sub><b>Figura 8</b> — Pedido</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Pedido** | Número do pedido (6 dígitos). Ao confirmar, o número aparece rapidamente na tela, entre barras verticais, para conferência visual. |

<p align="center">
  <img src="imagens/09-produto-pedido.jpg" alt="Produto do pedido" width="300"><br>
  <sub><b>Figura 9</b> — Produto do pedido</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Qtd Pendente** | Quantidade que ainda falta conferir do pedido informado. |
| 2 | **Produto** | Código de barras lido. |

O cliente é obtido do próprio pedido. Depois do produto, o fluxo segue igual ao da campanha (série, IMEI, registro e etiqueta).

---

## 7. Consulta dos últimos conferidos

Na leitura do produto (ou do pedido), pressione `Ctrl + Q` para ver as últimas 20 conferências feitas no coletor, na sessão atual:

<p align="center">
  <img src="imagens/10-consulta.jpg" alt="Últimos conferidos" width="300"><br>
  <sub><b>Figura 10</b> — Últimos conferidos</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Colunas** | Pedido, Hora, Barras, Código, Volume e Série. Use as setas para andar pelas colunas. |
| 2 | **Linha** | Escolha a linha e pressione `ENTER` para **reimprimir** a etiqueta do volume no `Local ETIQUETA` informado. Sem local informado, só mostra a lista. |

> ATENÇÃO → A lista fica guardada só enquanto a rotina está aberta. Ao sair com `ESC`, ela é perdida.

---

## 8. Teclas de atalho

| Tecla | Função |
|---|---|
| `Ctrl + Q` | Consulta os últimos conferidos e reimprime a etiqueta |
| `ESC` | Na tela inicial ou na leitura do produto: sai da rotina. Na tela de série: desiste da unidade e volta para a leitura do produto |

---

## 9. Mensagens da conferência

| Mensagem | Significado / o que fazer |
|---|---|
| **Produdo N encontrado** | Código lido não localizado (código de barras ou CLAC) ou sem amarração Produto x Cliente |
| **INFORME S/N** | Série em branco. Ler a etiqueta de série |
| **INFORME IMEI** | IMEI 1 em branco. Ler o IMEI 1 da caixa |
| **COLETADO PRODUTO** | Foi lido o código do produto ou o código de barras no lugar da série/IMEI |
| **INICIO INVALIDO** | Os 2 primeiros caracteres da série não batem com o `B1_XINISER` |
| **QTD CARACTERES** | A série não tem a quantidade de caracteres do `B1_XQTDSER`. Releia a série |
| **Serie ja registrada** | Série já coletada nos últimos dias (`MV_XDIASSN`), sem NF e sem baixa. Separe a unidade e avise o líder |
| **N encontrado ped** | Nenhum pedido da campanha (ou o pedido informado) pode receber o produto: produto fora da campanha, apanhe não finalizado, pedido já conferido ou em romaneio |
| **Finalizado!** | Conferência registrada sem local de etiqueta informado |

---

## 10. Informações adicionais

Os alertas de série/IMEI, as conferências registradas e as reimpressões de etiqueta ficam gravados no **Log de conferencia** e podem ser consultados no Protheus.

---

## 11. Resumo das Regras

| Função / Campo | Finalidade |
|---|---|
| `U_CONFCAMPANHA` (`CONFCAMPANHA.tlpp`) | Telas do coletor: cliente/campanha, local da etiqueta, produto, série/IMEI |
| `BUSCAPED` | Escolhe o pedido e registra a conferência da unidade (`DB_QTDLID`, `DB_STATUS`) |
| `GRAVASZ3` | Grava a série/IMEI conferido na SZ3, vinculado ao pedido |
| `CONTADOR` | Calcula a `Qtd Pendente` da campanha ou do pedido e o volume da etiqueta |
| `Consulta` | Consulta dos últimos conferidos (`Ctrl + Q`) e reimpressão |
| `U_impEtiEx` | Impressão da etiqueta do volume |
| `U_atuSts` / `U_xRetStatus` | Atualização do status do pedido |
| `logConferencia.u_gravaLog` | Gravação do log de conferência |
| `SDB` | Tarefa de conferência (`DB_TAREFA = 019`, `DB_STATUS` 3/4 = pendente, 1 = finalizada) e apanhe (`DB_TAREFA` 002/017) |
| `SC5` | Pedido: campanha (`C5_XCAMPAN`) e pendência de cliente (`C5_XPENCLI`) |
| `SZH` | Campanhas: prioridade (`ZH_PRIORID`) |
| `SZ1` | Romaneio: pedido em romaneio não é conferido |
| `SZ3` | Números de série (`Z3_NUMSER`, `Z3_PRODUTO`, `Z3_PV`, `Z3_CLIFOR`, `Z3_LOJA`, `Z3_DATAENT`, `Z3_USER`) |

---

## 12. Regras de Negócio – Resumo

1. A campanha é obrigatória; sem cliente informado, a rotina confere por pedido.
2. Só são conferidos pedidos com apanhe finalizado, sem romaneio e sem pendência de cliente.
3. O produto precisa ter amarração Produto x Cliente com o cliente informado (ou do pedido).
4. A unidade vai para o pedido mais antigo; empate é decidido pela prioridade da campanha e depois pelo código da campanha.
5. Série/IMEI é obrigatório quando `MV_XCHINSR` está ativo (ou o cliente está no `MV_XSNCLIA`) e o produto exige.
6. Uma série registrada sem NF e sem baixa bloqueia nova coleta durante `MV_XDIASSN` dias.
7. O volume da etiqueta é o que falta conferir do pedido + 1 (numeração decrescente).
8. Sem local de etiqueta, a conferência é registrada sem impressão.

---

[⬅ Voltar ao índice](../../README.md)

<p align="center">
  <img src="../../imagens/logo-lisa.png" alt="Lisa" width="110"><br>
  <sub>Lisa Logística Integrada Sulamericana · Tecnologia da Informação</sub>
</p>
