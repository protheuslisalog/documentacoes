<!-- PADRAO-LISA -->
<p align="center">
  <img src="../../imagens/banner-lisa.png" alt="Lisa Logística Integrada Sulamericana — Documentação de Sistemas" width="100%">
</p>

<h1 align="center">Validações do Endereçamento no Coletor</h1>
<p align="center"><b>ACD · Coletor</b> · Lisa Logística Integrada Sulamericana</p>

[⬅ Voltar ao índice](../../README.md)

---

## Sumário

- [1. Objetivo](#1-objetivo)
  - [1.1 Objetivo deste manual](#11-objetivo-deste-manual)
  - [1.2 O que são as validações do endereçamento](#12-o-que-são-as-validações-do-endereçamento)
  - [1.3 Requisitos de acesso](#13-requisitos-de-acesso)
- [2. Parâmetros de Configuração](#2-parâmetros-de-configuração)
- [3. Ordem das validações](#3-ordem-das-validações)
- [4. Endereçamento obrigatório por NF](#4-endereçamento-obrigatório-por-nf)
- [5. Bloqueio de múltiplos produtos no endereço](#5-bloqueio-de-múltiplos-produtos-no-endereço)
- [6. Mensagens do endereçamento](#6-mensagens-do-endereçamento)
- [7. Perguntas frequentes](#7-perguntas-frequentes)
- [8. Resumo das Regras](#8-resumo-das-regras)
- [9. Regras de Negócio – Resumo](#9-regras-de-negócio--resumo)

---

## 1. Objetivo

### 1.1 Objetivo deste manual

Orientar o operador sobre os bloqueios que podem aparecer no endereçamento pelo coletor e registrar as regras, parâmetros e mensagens para a T.I. e os key users.

### 1.2 O que são as validações do endereçamento

São duas validações extras feitas no momento em que o operador lê o endereço de destino no endereçamento do coletor, antes de o sistema confirmar a armazenagem:

- **Endereçamento obrigatório por Nota Fiscal:** quando ligado, só é possível endereçar informando a NF de entrada.
- **Bloqueio de múltiplos produtos no endereço:** nos endereços marcados com esse bloqueio, só pode ficar guardado um único produto.

O objetivo é evitar erros de armazenagem que depois geram divergência de saldo e retrabalho no inventário.

> ATENÇÃO → As validações valem apenas para o endereçamento feito pelo coletor (rotina `ACDV060`). O endereçamento feito pela tela do Protheus não passa por elas.

### 1.3 Requisitos de acesso

- **Fonte:** `ACD060VE.PRW` (`U_ACD060VE`) – ponto de entrada da rotina padrão
- **Rotina:** `ACDV060` – Endereçamento (SIGAACD)
- **Coletor:** terminal RF

---

## 2. Parâmetros de Configuração

| Parâmetro | Conteúdo | Descrição |
|---|---|---|
| `MV_XSEMDBL` | Lógico (padrão `.F.`) | Quando `.T.`, bloqueia o endereçamento sem Nota Fiscal informada. Vale para a filial inteira |

### Campos de cadastro utilizados

| Campo | Tabela | Descrição |
|---|---|---|
| `BE_XBLQMPR` | Endereços (SBE) | `S` = o endereço aceita um único produto. Qualquer outro valor ou em branco = sem bloqueio |
| `BF_PRODUTO` / `BF_QUANT` | Saldos por Endereço (SBF) | Produto e quantidade já guardados no endereço. Só conta saldo maior que zero |

> ATENÇÃO → O parâmetro vale para a filial inteira; o bloqueio de múltiplos produtos vale endereço por endereço. É possível marcar só os endereços de picking, por exemplo, e deixar o pulmão livre.

---

## 3. Ordem das validações

```text
Operador lê o endereço de destino
       ↓
MV_XSEMDBL ligado e NF em branco? ── Sim ──► Bloqueia (Figura 1)
       ↓ Não
Endereço com BE_XBLQMPR = S? ─────── Não ──► Libera
       ↓ Sim
Mais de um produto na distribuição? ─ Sim ──► Bloqueia (Figura 2)
       ↓ Não
Endereço com saldo de outro produto? ─ Sim ─► Bloqueia (Figura 3)
       ↓ Não
Libera – endereçamento segue pela rotina padrão
```

Em qualquer bloqueio, o alerta fica na tela por cerca de 5 segundos (ou até o operador confirmar) e o coletor volta para a tela anterior. Nada é endereçado.

---

## 4. Endereçamento obrigatório por NF

Com o parâmetro `MV_XSEMDBL` ligado (`.T.`) na filial, o coletor verifica se o operador informou o número da Nota Fiscal no endereçamento. Se a NF estiver em branco, o endereçamento é bloqueado:

<p align="center">
  <img src="imagens/01-bloqueio-nf.jpg" alt="Bloqueio sem NF" width="300"><br>
  <sub><b>Figura 1</b> — Endereçamento sem NF bloqueado</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Mensagem** | `Bloqueado utilizar por NF`: o endereçamento precisa ser feito informando a Nota Fiscal de entrada. |

### O que o operador deve fazer

1. Sair da tela de endereçamento atual.
2. Iniciar o endereçamento novamente informando o número e a série da Nota Fiscal de entrada.
3. Ler o produto e o endereço normalmente.

Se o operador não tiver a NF em mãos, deve procurar o líder do recebimento. A T.I. só desliga o parâmetro a pedido da coordenação da operação.

---

## 5. Bloqueio de múltiplos produtos no endereço

Quando o endereço lido está marcado com `BE_XBLQMPR = S`, o coletor faz duas conferências, nesta ordem:

1. **O que está sendo endereçado:** se a distribuição atual leva mais de um produto diferente para o endereço, bloqueia (Figura 2).
2. **O que já está no endereço:** se o endereço já tem saldo (SBF, quantidade maior que zero) de um produto diferente do que está sendo endereçado, bloqueia e mostra o código do produto que já está lá (Figura 3).

O endereçamento é liberado quando o endereço está vazio ou quando o saldo que já existe nele é do mesmo produto.

<p align="center">
  <img src="imagens/02-multi-produtos.jpg" alt="Mais de um produto" width="300"><br>
  <sub><b>Figura 2</b> — Mais de um produto sendo endereçado no mesmo endereço</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Mensagem** | `Bloqueado multi produtos. Mais de um produto p/ o endereco`: separar os produtos e endereçar cada um em um endereço diferente. |

<p align="center">
  <img src="imagens/03-endereco-com-saldo.jpg" alt="Endereço com saldo de outro produto" width="300"><br>
  <sub><b>Figura 3</b> — Endereço já tem saldo de outro produto (exemplo: produto 000123)</sub>
</p>

| Nº | Item | Descrição |
|---|---|---|
| 1 | **Mensagem** | `Bloqueado multi produtos. Endereco com saldo do produto XXXXX`: o endereço já guarda o produto indicado. Escolher outro endereço livre ou que já tenha o mesmo produto. |

> ATENÇÃO → Se o produto indicado na Figura 3 não deveria estar no endereço, avise o líder para verificar o saldo: pode ser um erro de endereçamento anterior.

### Exemplos

| Situação do endereço | Produto sendo endereçado | Resultado |
|---|---|---|
| Vazio (sem saldo na SBF) | Produto A | Liberado |
| Com saldo do produto A | Produto A | Liberado |
| Com saldo do produto B | Produto A | Bloqueado – Figura 3 (mostra o código do B) |
| Qualquer situação | Produtos A e B na mesma distribuição | Bloqueado – Figura 2 |
| Endereço sem o bloqueio (`BE_XBLQMPR` ≠ `S`) | Qualquer | Liberado (validação não se aplica) |

---

## 6. Mensagens do endereçamento

| Mensagem | Significado / o que fazer |
|---|---|
| **Bloqueado utilizar por NF** | Parâmetro `MV_XSEMDBL` ligado e NF não informada. Refazer o endereçamento informando a NF |
| **Bloqueado multi produtos. Mais de um produto p/ o endereco** | Mais de um produto diferente indo para um endereço com bloqueio. Endereçar cada produto em um endereço |
| **Bloqueado multi produtos. Endereco com saldo do produto XXXXX** | Endereço com bloqueio já tem saldo de outro produto. Usar outro endereço; se o saldo estiver errado, avisar o líder |

---

## 7. Perguntas frequentes

**O bloqueio de múltiplos produtos considera lote?**
Não. A comparação é feita só pelo código do produto. Lotes diferentes do mesmo produto podem ficar no mesmo endereço.

**Um endereço com saldo zerado ainda bloqueia?**
Não. Só conta saldo com quantidade maior que zero na SBF. Se o endereço foi esvaziado, ele aceita qualquer produto de novo.

**Como libero um endereço para receber vários produtos?**
Alterando o campo `BE_XBLQMPR` do endereço no Cadastro de Endereços para um valor diferente de `S`.

**A validação vale para todas as filiais?**
O bloqueio por NF depende do parâmetro `MV_XSEMDBL` de cada filial. O bloqueio de múltiplos produtos depende da marcação de cada endereço.

---

## 8. Resumo das Regras

| Função / Campo | Finalidade |
|---|---|
| `U_ACD060VE` (`ACD060VE.PRW`) | Ponto de entrada da `ACDV060`, chamado no início da validação do endereço lido. Retorna `.T.` (libera) ou `.F.` (bloqueia) |
| `VldMultPrd` | Valida o bloqueio de múltiplos produtos: distribuição (`aDist`) e saldo do endereço (SBF) |
| `MV_XSEMDBL` | Obriga a NF no endereçamento (`CNOTA` preenchida) |
| `SBE` | Endereços: bloqueio de múltiplos produtos (`BE_XBLQMPR`), índice 1 (`BE_FILIAL + BE_LOCAL + BE_LOCALIZ`) |
| `SBF` | Saldos por endereço: produtos com `BF_QUANT > 0` no armazém + endereço |
| `CNOTA`, `CARMAZEM`, `CENDERECO`, `aDist` | Variáveis da rotina padrão `ACDV060` usadas pelo ponto de entrada |

---

## 9. Regras de Negócio – Resumo

1. Com `MV_XSEMDBL = .T.` na filial, o endereçamento no coletor exige a Nota Fiscal.
2. Endereço com `BE_XBLQMPR = S` aceita um único produto.
3. Uma mesma distribuição não pode levar mais de um produto para um endereço com bloqueio.
4. Endereço com bloqueio que já tem saldo de outro produto não recebe o endereçamento; a mensagem mostra o produto que está lá.
5. Endereço vazio (sem saldo maior que zero na SBF) ou com saldo do mesmo produto é liberado.
6. O lote não é considerado: a comparação é só pelo código do produto.
7. As validações valem apenas para o endereçamento pelo coletor (`ACDV060`).

---

[⬅ Voltar ao índice](../../README.md)

<p align="center">
  <img src="../../imagens/logo-lisa.png" alt="Lisa" width="110"><br>
  <sub>Lisa Logística Integrada Sulamericana · Tecnologia da Informação</sub>
</p>
