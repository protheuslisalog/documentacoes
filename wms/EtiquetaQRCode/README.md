<!-- PADRAO-LISA -->
<p align="center">
  <img src="../../imagens/banner-lisa.png" alt="Lisa Logística Integrada Sulamericana — Documentação de Sistemas" width="100%">
</p>

<h1 align="center">Etiqueta de Palete (QR Code)</h1>
<p align="center"><b>WMS · Coletor</b> · Lisa Logística Integrada Sulamericana</p>

[⬅ Voltar ao índice](../../README.md)

---

## Sumário

- [1. Objetivo](#1-objetivo)
  - [1.1 Objetivo deste manual](#11-objetivo-deste-manual)
  - [1.2 O que é a etiqueta de palete](#12-o-que-é-a-etiqueta-de-palete)
  - [1.3 Requisitos de acesso](#13-requisitos-de-acesso)
- [2. Pré-requisitos e campos utilizados](#2-pré-requisitos-e-campos-utilizados)
- [3. Código do produto (EAN)](#3-código-do-produto-ean)
- [4. Modelo do QR Code](#4-modelo-do-qr-code)
- [5. Modos de impressão](#5-modos-de-impressão)
  - [5.1 Modo Inventário](#51-modo-inventário)
  - [5.2 Modo Recebimento](#52-modo-recebimento)
- [6. Layout da etiqueta](#6-layout-da-etiqueta)
  - [6.1 Etiqueta do modo Inventário](#61-etiqueta-do-modo-inventário)
  - [6.2 Etiqueta do modo Recebimento](#62-etiqueta-do-modo-recebimento)
  - [6.3 Tamanho e posição do QR Code](#63-tamanho-e-posição-do-qr-code)
- [7. Leitura no inventário (ACDV035)](#7-leitura-no-inventário-acdv035)
- [8. Mensagens](#8-mensagens)
- [9. Perguntas frequentes](#9-perguntas-frequentes)
- [10. Resumo das Regras](#10-resumo-das-regras)
- [11. Regras de Negócio – Resumo](#11-regras-de-negócio--resumo)

---

## 1. Objetivo

### 1.1 Objetivo deste manual

Orientar o usuário na impressão da **etiqueta de palete com QR Code** e registrar as regras, campos e mensagens da rotina, e da leitura da etiqueta no inventário pelo coletor, para a T.I. e os key users.

### 1.2 O que é a etiqueta de palete

É uma etiqueta 10 x 15 cm com um QR Code que leva o **código do produto (EAN)** e a **quantidade do palete**. Na contagem de inventário pelo coletor (ACDV035), uma única leitura do QR Code identifica o produto e informa a quantidade, sem digitação.

A etiqueta pode ser impressa de duas formas:

- **Inventário:** o usuário informa o produto e a quantidade do palete.
- **Recebimento:** o sistema gera uma etiqueta para cada endereçamento de uma nota fiscal de entrada já endereçada, com o endereço impresso.

> ATENÇÃO → O código usado na etiqueta é o `B1_CODBAR`. Se ele estiver vazio, é usado o `B1_CODCLAC`. Produto sem os dois códigos não imprime.

### 1.3 Requisitos de acesso

- **Fonte:** `XETQPLT.prw` (`U_XETQPLT`), com os pontos de entrada `CBINV01` e `V035ALTQTD`
- **Acesso:** Ambiente **42 – WMS** › Etiquetas › Outras Etiquetas › **Etiqueta QRCode**
- **Impressora:** Zebra 203 dpi cadastrada no ACD (`CB5`), com etiqueta 10 x 15 cm
- **Coletor:** terminal RF, rotina de inventário `ACDV035`

---

## 2. Pré-requisitos e campos utilizados

| Item | Tabela | Descrição |
|---|---|---|
| `CB5_CODIGO` | Impressoras ACD (CB5) | Impressora Zebra onde a etiqueta é impressa |
| `B1_CODBAR` | Produtos (SB1) | EAN do produto. É o primeiro código procurado |
| `B1_CODCLAC` | Produtos (SB1) | Código alternativo, usado quando o `B1_CODBAR` está vazio |
| `B1_GRUPO` | Produtos (SB1) | Liga o produto ao cliente pela `SZG` |
| `ZG_GRUPO`, `ZG_CLIENTE`, `ZG_LOJA` | Grupo x Cliente (SZG) | Cliente do grupo do produto, impresso na etiqueta |
| `A1_NOME` | Clientes (SA1) | Nome do cliente impresso na etiqueta |
| `DA_SALDO` | Saldos a Distribuir (SDA) | Valida se a NF está toda endereçada (modo Recebimento) |
| `DB_LOCAL`, `DB_LOCALIZ`, `DB_QUANT` | Movimentos de Distribuição (SDB) | Endereçamentos da NF: uma etiqueta por registro (modo Recebimento) |

---

## 3. Código do produto (EAN)

O código que vai no QR Code e no campo **EAN** da etiqueta é escolhido nesta ordem:

```text
Produto encontrado na SB1?
       ↓ Sim                     Não ──► "Produto não encontrado."
B1_CODBAR preenchido? ── Sim ──► usa o B1_CODBAR
       ↓ Não
B1_CODCLAC preenchido? ─ Sim ──► usa o B1_CODCLAC
       ↓ Não
Não imprime ──► "Produto sem EAN cadastrado (B1_CODBAR / B1_CODCLAC)."
```

### Exemplos

| `B1_CODBAR` | `B1_CODCLAC` | Código na etiqueta |
|---|---|---|
| `7898640052809` | (qualquer) | `7898640052809` |
| (vazio) | `LIV221` | `LIV221` |
| (vazio) | (vazio) | Não imprime – mensagem de erro |

> ATENÇÃO → No modo Recebimento, o produto sem os dois códigos não interrompe a impressão: ele fica de fora e é listado na tela de confirmação.

---

## 4. Modelo do QR Code

### Conteúdo

```text
PLT|<EAN>|<QUANTIDADE>
```

| Parte | Descrição |
|---|---|
| `PLT` | Prefixo fixo que identifica o QR Code como etiqueta de palete |
| `EAN` | Código do produto: `B1_CODBAR` ou, se vazio, `B1_CODCLAC` (ver [item 3](#3-código-do-produto-ean)) |
| `QUANTIDADE` | Quantidade do palete, com ponto como separador decimal |

### Exemplos

```text
PLT|7891234567895|120
PLT|LIV221|30
```

> ATENÇÃO → Quando o conteúdo é curto, a impressão completa o QR Code com espaços no final, para todas as etiquetas saírem do mesmo tamanho (ver [item 6.3](#63-tamanho-e-posição-do-qr-code)). Esses espaços são ignorados na leitura.

---

## 5. Modos de impressão

Ao abrir a rotina, o usuário escolhe o modo de impressão.

<p align="center">
  <img src="imagens/01-tela-escolha-modo.png" alt="Tela de escolha do modo de impressão"><br>
  <sub><b>Figura 1</b> — Tela de escolha do modo de impressão</sub>
</p>

| Botão | Descrição |
|---|---|
| **Inventário** | Abre a tela do modo Inventário |
| **Recebimento** | Abre a tela do modo Recebimento |
| **Sair** | Encerra a rotina |

Após imprimir, a tela do modo escolhido é reaberta para a próxima impressão. **Cancelar** volta para a escolha do modo.

```text
Escolha do modo
       ↓
┌──────┴──────┐
Inventário   Recebimento
   ↓              ↓
Parâmetros    Parâmetros
   ↓              ↓
Impressão     Impressão
   ↓              ↓
Reabre a tela do modo
       ↓
Cancelar → volta para a escolha do modo
```

---

### 5.1 Modo Inventário

Imprime a etiqueta de um palete informando o produto e a quantidade.

<p align="center">
  <img src="imagens/02-tela-modo-inventario.png" alt="Tela do modo Inventário"><br>
  <sub><b>Figura 2</b> — Tela do modo Inventário</sub>
</p>

| Campo | Descrição | Validação |
|---|---|---|
| **Produto** | Código do produto | Deve existir na `SB1` (consulta F3) |
| **Qtd. no palete** | Quantidade do palete | Maior que zero |
| **Nº de etiquetas** | Número de cópias da etiqueta | Maior que zero, padrão 1 |
| **Impressora (CB5)** | Código da impressora do ACD | Deve existir na `CB5` (consulta F3) |

### Funcionamento

1. Busca o produto na `SB1` e escolhe o código (ver [item 3](#3-código-do-produto-ean)).
2. Monta o QR Code com o código e a quantidade informada.
3. Envia as etiquetas para a impressora da `CB5`.
4. Reabre a tela com **produto e quantidade limpos**, mantendo **nº de etiquetas e impressora**.

> ATENÇÃO → Produto inexistente ou sem `B1_CODBAR` e sem `B1_CODCLAC` não imprime e exibe mensagem.

---

### 5.2 Modo Recebimento

Imprime as etiquetas de todos os paletes de uma nota fiscal de entrada já endereçada, com o endereço impresso.

<p align="center">
  <img src="imagens/03-tela-modo-recebimento.png" alt="Tela do modo Recebimento"><br>
  <sub><b>Figura 3</b> — Tela do modo Recebimento</sub>
</p>

| Campo | Descrição | Obrigatório |
|---|---|---|
| **Nota fiscal** | Número da NF de entrada (`F1_DOC`) | Sim |
| **Série** | Série da NF (`F1_SERIE`) | Não |
| **Fornecedor** | Fornecedor da NF (`F1_FORNECE`, consulta F3) | Sim |
| **Loja** | Loja do fornecedor (`F1_LOJA`) | Sim |
| **Nº etiquetas por palete** | Cópias de cada etiqueta, padrão 1 | Sim |
| **Impressora (CB5)** | Código da impressora do ACD | Sim |

### Funcionamento

```text
NF informada
     ↓
Existe na SF1? ─────────────────────── Não ──► "Nota fiscal não encontrada."
     ↓ Sim
Itens com controle de endereço na SDA? Não ──► "A NF não possui itens com controle de endereço."
     ↓ Sim
Saldo a endereçar (DA_SALDO) > 0? ──── Sim ──► "A NF ainda possui saldo a endereçar." (não imprime)
     ↓ Não
Endereçamentos da NF na SDB
     ↓
Produto tem B1_CODBAR ou B1_CODCLAC? ─ Não ──► listado como "sem EAN" e não impresso
     ↓ Sim
Confirmação do usuário (quantidade de etiquetas + produtos sem EAN)
     ↓
Uma etiqueta por endereçamento
```

### Filtro dos endereçamentos (SDB)

| Campo | Condição |
|---|---|
| `DB_DOC` / `DB_SERIE` / `DB_CLIFOR` / `DB_LOJA` | Dados da NF informada |
| `DB_ORIGEM` | `SD1` |
| `DB_ESTORNO` | Diferente de `S` |
| `DB_TM` | Menor ou igual a `500` |
| `DB_LOCALIZ` | Preenchido |

Ordem de impressão: `DB_LOCAL`, `DB_LOCALIZ`, `DB_PRODUTO`.

> ATENÇÃO → Só imprime quando a NF estiver totalmente endereçada. Na reabertura da tela, os dados da NF são limpos; nº de etiquetas e impressora são mantidos.

---

## 6. Layout da etiqueta

**Formato:** 10 x 15 cm (retrato), Zebra 203 dpi → 800 x 1200 dots, ZPL via `CB5`.

### 6.1 Etiqueta do modo Inventário

<p align="center">
  <img src="imagens/04-etiqueta-inventario.png" alt="Etiqueta do modo Inventário" width="320"><br>
  <sub><b>Figura 4</b> — Etiqueta do modo Inventário</sub>
</p>

| Nº | Informação | Origem |
|---|---|---|
| 1 | **QR Code** | `PLT\|código\|quantidade`, centralizado |
| 2 | **Produto e descrição** | `B1_COD`, `B1_DESC` |
| 3 | **EAN** | `B1_CODBAR` ou, se vazio, `B1_CODCLAC` |
| 4 | **Quantidade** | Informada na tela |
| 5 | **Cliente** | `B1_GRUPO` → `SZG` (`ZG_CLIENTE`/`ZG_LOJA`) → `SA1` (`A1_NOME`) |
| 6 | **Usuário e emissão** | Nome completo do usuário, data base e hora |

### 6.2 Etiqueta do modo Recebimento

<p align="center">
  <img src="imagens/05-etiqueta-recebimento.png" alt="Etiqueta do modo Recebimento" width="320"><br>
  <sub><b>Figura 5</b> — Etiqueta do modo Recebimento</sub>
</p>

| Nº | Informação | Origem |
|---|---|---|
| 1 | **QR Code** | `PLT\|código\|DB_QUANT`, à esquerda |
| 2 | **Endereço** | `DB_LOCALIZ` |
| 3 | **Armazém e NF** | `DB_LOCAL`, `F1_DOC`/`F1_SERIE` |
| 4 | **Produto e descrição** | `B1_COD`, `B1_DESC` |
| 5 | **EAN** | `B1_CODBAR` ou, se vazio, `B1_CODCLAC` |
| 6 | **Quantidade** | `DB_QUANT` do endereçamento |
| 7 | **Cliente** | `B1_GRUPO` → `SZG` → `SA1` |
| 8 | **Usuário e emissão** | Nome completo do usuário, data base e hora |

> ATENÇÃO → Quando não houver cliente vinculado ao grupo do produto, a etiqueta imprime `NAO INFORMADO`. Os caracteres `^` e `~` são removidos dos textos impressos para não quebrar o ZPL.

### 6.3 Tamanho e posição do QR Code

O tamanho natural de um QR Code muda conforme o texto que ele carrega: um código curto (`LIV221`) gera um QR pequeno e um EAN de 13 dígitos gera um QR maior. Para **todas as etiquetas saírem iguais**, a função `XQrZpl` monta o QR Code assim:

1. Completa com espaços os textos com menos de 15 caracteres.
2. Codifica o QR Code sempre no mesmo modo (byte), correção de erro **M**.
3. Escolhe a ampliação conforme o tamanho do QR, para ele ficar com cerca de **250 dots (≈ 3,1 cm)**.
4. Centraliza o QR Code na área reservada para ele:

| Modo | Área do QR Code (dots) |
|---|---|
| Inventário | Centro horizontal da etiqueta, entre as linhas de 105 e 470 |
| Recebimento | Lado esquerdo (x 30 a 330), entre as linhas de 90 e 420 |

> ATENÇÃO → A Zebra imprime o QR Code um pouco abaixo da posição informada no ZPL. O ajuste fica no `#Define XQROFFSET` do fonte (padrão `9` dots por ampliação): diminuir sobe o QR Code, aumentar desce.

---

## 7. Leitura no inventário (ACDV035)

Permite que a contagem de inventário no coletor reconheça o QR Code do palete e assuma a quantidade da etiqueta.

| Ponto de entrada | O que faz |
|---|---|
| `CBINV01` | Chamado na leitura da etiqueta do produto. Quando o conteúdo começa com `PLT\|`, separa o código e a quantidade, devolve o **código** para o fluxo padrão da ACDV035 e guarda a **quantidade do palete** |
| `V035ALTQTD` | Se houver quantidade de palete guardada pela `CBINV01`, ela substitui a quantidade da etiqueta e é zerada em seguida |

A quantidade só é guardada quando a chamada vem da leitura do produto (`VLDETIPRO`). Na localização do mestre (`VLDMETI`) o PE também é chamado e não pode deixar quantidade pendente para a próxima leitura.

```text
Leitura no coletor
        ↓
Começa com "PLT|"? ── Não ──► segue o padrão (código bipado direto)
        ↓ Sim
QR válido? (3 partes, código preenchido e qtd > 0) ── Não ──► devolve como lido → "Leitura invalida"
        ↓ Sim
Devolve o código para a ACDV035
        ↓
Chamada por VLDETIPRO? ── Não ──► não guarda quantidade
        ↓ Sim
Guarda a quantidade do palete
        ↓
V035ALTQTD assume a quantidade e a zera para a próxima leitura
```

> ATENÇÃO → O código bipado diretamente continua funcionando no fluxo padrão da ACDV035, com a quantidade informada pelo usuário.

---

## 8. Mensagens

| Mensagem | Significado / o que fazer |
|---|---|
| **Produto não encontrado.** | Produto inexistente na `SB1`. Conferir o código informado |
| **Produto sem EAN cadastrado (B1_CODBAR / B1_CODCLAC).** | Os dois códigos estão vazios. Cadastrar o EAN no produto |
| **Não foi possível abrir a impressora XXXXX.** | Impressora da `CB5` não disponível. Conferir o código e a fila da impressora |
| **Nota fiscal não encontrada.** | NF inexistente na `SF1` para o fornecedor/loja informados |
| **A NF não possui itens com controle de endereço.** | Nenhum registro na `SDA` para a NF |
| **A NF ainda possui saldo a endereçar (X).** | `DA_SALDO` maior que zero. Finalizar o endereçamento antes de imprimir |
| **Nenhuma etiqueta a imprimir para esta NF.** | Nenhum endereçamento válido, ou todos os produtos sem código. A mensagem lista os produtos sem EAN |
| **Serão impressas N etiqueta(s) da NF ... Confirma?** | Confirmação do modo Recebimento. Lista os produtos sem EAN em `B1_CODBAR` / `B1_CODCLAC`, que não serão impressos |
| **Leitura invalida** (coletor) | QR Code `PLT\|` fora do formato esperado |

---

## 9. Perguntas frequentes

**O produto não tem EAN no `B1_CODBAR`. Dá para imprimir?**
Sim, se o código estiver cadastrado no `B1_CODCLAC`. A etiqueta usa esse código no QR Code e no campo EAN.

**Por que o QR Code de um produto com código curto sai do mesmo tamanho que o de um EAN?**
Porque a rotina completa o conteúdo e ajusta a ampliação para todas as etiquetas ficarem iguais (ver [item 6.3](#63-tamanho-e-posição-do-qr-code)).

**O QR Code saiu cortado ou encostando na linha. O que fazer?**
Avisar a T.I. para ajustar o `XQROFFSET` no fonte, de acordo com a impressora.

**A NF tem produtos sem EAN. As outras etiquetas saem?**
Sim. Os produtos sem código são listados na confirmação e ficam de fora; os demais são impressos.

---

## 10. Resumo das Regras

| Função / Campo | Finalidade |
|---|---|
| `U_XETQPLT` (`XETQPLT.prw`) | Impressão da etiqueta de palete nos modos Inventário e Recebimento |
| `XDadosProd` | Monta os dados da etiqueta e escolhe o código: `B1_CODBAR` ou `B1_CODCLAC` |
| `XQrZpl` | Monta o ZPL do QR Code sempre com o mesmo tamanho e centralizado |
| `XZplEtq` | Monta o ZPL da etiqueta (layout Inventário ou Recebimento) |
| `CBINV01` | Converte o QR Code do palete no código do produto para a ACDV035 |
| `V035ALTQTD` | Assume a quantidade do palete na contagem |
| `XCAMPOALT` | `#Define` com o campo alternativo do código (`B1_CODCLAC`) |
| `XQROFFSET` | `#Define` com o ajuste vertical do QR Code na Zebra |
| `SDA` / `DA_SALDO` | Valida se a NF está toda endereçada |
| `SDB` | Endereçamentos da NF (uma etiqueta por registro) |
| `SZG` / `SA1` | Cliente impresso na etiqueta a partir do `B1_GRUPO` |
| `CB5` | Impressora utilizada na impressão |

---

## 11. Regras de Negócio – Resumo

1. O QR Code segue o formato `PLT|<EAN>|<QUANTIDADE>`.
2. O código do QR Code e do campo EAN é o `B1_CODBAR`; se ele estiver vazio, é usado o `B1_CODCLAC`.
3. Produto sem `B1_CODBAR` e sem `B1_CODCLAC` não imprime e exibe mensagem.
4. No modo Inventário, o usuário informa produto, quantidade, nº de etiquetas e impressora.
5. No modo Recebimento, só imprime quando a NF estiver totalmente endereçada (sem `DA_SALDO`).
6. No Recebimento, é gerada uma etiqueta por endereçamento da `SDB`, com endereço, armazém e NF.
7. Produtos da NF sem código são listados na confirmação e não são impressos.
8. O cliente da etiqueta vem de `B1_GRUPO` → `SZG` → `SA1`; sem vínculo, imprime `NAO INFORMADO`.
9. O QR Code sai sempre do mesmo tamanho (≈ 3,1 cm) e centralizado na sua área, qualquer que seja o código.
10. Após imprimir, a tela do modo é reaberta mantendo nº de etiquetas e impressora.
11. Na ACDV035, a `CBINV01` devolve o código do QR Code para o fluxo padrão.
12. A quantidade do palete só é considerada na leitura do produto (`VLDETIPRO`).
13. A `V035ALTQTD` assume a quantidade do palete e a zera após o uso.
14. QR Code fora do formato é devolvido como lido e a ACDV035 exibe "Leitura invalida".
15. O código bipado diretamente continua funcionando no fluxo padrão.

---

[⬅ Voltar ao índice](../../README.md)

<p align="center">
  <img src="../../imagens/logo-lisa.png" alt="Lisa" width="110"><br>
  <sub>Lisa Logística Integrada Sulamericana · Tecnologia da Informação</sub>
</p>
