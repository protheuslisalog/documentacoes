<!-- PADRAO-LISA -->
<p align="center">
  <img src="../../imagens/banner-lisa.png" alt="Lisa Logística Integrada Sulamericana — Documentação de Sistemas" width="100%">
</p>

<h1 align="center">Conferência 1PN</h1>
<p align="center"><b>WMS</b> · Lisa Logística Integrada Sulamericana</p>

[⬅ Voltar ao índice](../../README.md)

---

## Sumário

- [1. Objetivo](#1-objetivo)
- [2. Parâmetros de Configuração](#2-parâmetros-de-configuração)
- [3. Processo de conferência](#3-processo-de-conferência)
- [4. Conferência com números de série](#4-conferência-com-números-de-série)
- [5. Finalização da conferência](#5-finalização-da-conferência)
- [6. Modalidades Volumes e Etiqueta](#6-modalidades-volumes-e-etiqueta)
- [7. Bloqueio e desbloqueio da conferência](#7-bloqueio-e-desbloqueio-da-conferência)
- [8. Teclas de atalho](#8-teclas-de-atalho)
- [9. Mensagens da conferência](#9-mensagens-da-conferência)
- [10. Informações adicionais](#10-informações-adicionais)

---

## 1. Objetivo

Realizar a conferência dos pedidos que possuem mais de uma unidade ou produto.

> ATENÇÃO → Pedidos com apenas 1 produto e 1 unidade não são finalizados por esta rotina.

---

## 2. Parâmetros de Configuração

| Campo | Conteúdo | Descrição |
|---|---|---|
| `MV_XCHINSR` | Lógico | Indica se deve coletar número de série do produtos na conferência |
| `MV_XCHIQTD` | Lógico | Indica se deve informar a quantidade após informar o código de barras do produto |
| `MV_XCHCHVE` | Lógico | Indica se permite localiza o pedido pela Chave da NFe |
| `MV_XETDNFA` | Código do cliente e loja | Imprimir etiqueta danfe simplificada |
| `MV_XNAODNF` | Código do cliente e loja | Não deve imprimir danfe |
| `MV_XABCCLI` | Código do cliente e loja | Realiza integração com sistema Atom (Ambar-X) |
| `MV_XSNCLIA` | Código do cliente e loja | Não realiza coleta de série no apanhe, apenas na conferência |
| `MV_XCONDOC` | Lógico | Realiza a impressão de documentos registrados na Api Documentos |
| `MV_XCONVIP` | Código do cliente e loja | Realiza a impressão de etiquetas dos Correios pelo sistema Vipp |
| `MV_XCONTOT` | Código do cliente e loja | Realiza a impressão de etiquetas da Total Express pela integração Api Total |
| `MV_XIDCORR` | Código da transportadora | Lista de códigos dos correios para integração Vipp |
| `MV_XIDTOTA` | Código da transportadora | Lista de códigos da TotalExpress para integracao |
| `MV_XCLINFR` | Código do cliente e loja | Realiza integração com sistema Infracommerce |
| `MV_XAPINFR` | Caractere | Endereço do Server Api Infracommerce |
| `MV_XSNCVLD` | Código do cliente e loja | Realiza a validação do serial coletado com a entrada do produto | 
| `MV_XSNLD` | Lógico | Realiza a validação do serial coletado com a entrada do produto |
| `MV_X1PNESC` | Lógico | Permite finalizar a conferência apenas quando pressionado ESC |
| `MV_XMINCAR` | Numérico | Quantidade mínima de caracteres para leitura do número de série |
| `MV_XDIASSN` | Numérico | Quantidade de dias para validar permitir uma nova coleta do mesmo número de série já registrado para outro pedido (para os casos de produtos retornados ao armazém, como por exemplo devoluções) |
| `MV_XALTSER` | Lógico | Valida a quantidade de seriais coletados com a quantidade dos produtos conferidos |
| `MV_XDNF000` | Código do cliente e loja | Não completa com zeros a esquerda o número da NF para localizar o arquivo PDF DANFE |
| `MV_XBLQCONF` | Lógico | Realiza o bloqueio da conferência do pedido que registrou divergências ao tentar finalizar |
| `MV_X1PNBUS` | Lógico | Só deve realizar a busca do pedido para conferência após a quantidade total ser registrada |
| `MV_XUSREXC` | Código do usuário | Usuários que podem realizar o desbloqueio da conferência do pedido |
| `MX_XVOLMAX` | Numérico | Quantidade máxima de volumes aceita ao finalizar a conferência (padrão 20; 0 = sem limite). Atenção: o nome do parâmetro começa com **MX_** |
| `INFORMAPESOCONF1PN` | Lógico (configuração por cliente, via `XGETMV`) | Solicita o peso líquido e o peso bruto junto com a quantidade de volumes ao finalizar |

### Campos de cadastro utilizados

| Campo | Tabela | Descrição |
|---|---|---|
| `B1_XNUMSER` | Produto | `S` = produto exige coleta de número de série |
| `B1_XEMAI` | Produto | `1` = produto com IMEI (coleta IMEI 1 e IMEI 2) |
| `B1_XINISER` | Produto | Início (prefixo) obrigatório do número de série |
| `B1_XQTDSER` | Produto | Quantidade de caracteres do número de série (preenchido automaticamente pelo histórico de séries do produto) |
| `B1_XSERIEE` | Produto | `E` = valida se o número de série teve entrada no armazém |
| `B1_XCONV1` a `B1_XCONV9` | Produto | Quantidade de unidades por embalagem para leitura de DUN-14 (conforme o dígito indicador) |
| `B1_CODCLAC` | Produto | Código alternativo (CLAC) aceito na leitura do produto |
| `A1_XINIPRO` | Cliente | Prefixo do código do produto para leitura do padrão Electrolux (código de 31 caracteres) |
| `ZA3_CODFOR` / `ZA3_CODCLI` | Produto x Fornecedor (ZA3) | Código do produto no fornecedor e código do produto do cliente, usados na leitura do padrão Electrolux |
| `A1_XFOLDER` | Cliente | Pasta onde ficam os PDFs das DANFEs recebidas pela API |
| `C5_XLIBSN` | Pedido | `S` = pedido liberado para ser conferido sem coleta de número de série |
| `ZAE_STAG` | Produto x Cliente | `S` = produto com Service Tag (7 caracteres) |
| `ZCI_INFEMB` | Cliente | `S` = solicita o código de barras da embalagem ao fechar cada volume |

---

## 3. Processo de conferência

### Fluxo

```text
Informar pedido
       ↓
Informar produtos
       ↓
Informar quantidade total de volumes
```

Acesse a rotina **conf1pn** para iniciar a conferência do pedido:

<p align="center">
  <img src="imagens/01acessandorotina.png" alt="Conferência 1PN"><br>
  <sub><b>Figura 1</b></sub>
</p>

Preencher os campos conforme necessidade:

<p align="center">
  <img src="imagens/02parametrosiniciais.png" alt="Conferência 1PN"><br>
  <sub><b>Figura 2</b></sub>
</p>

- `Local DANFE` — Código da fila de impressão da DANFE;
- `lOCAL ETIQUETA` — Código da fila de impressão da etiqueta;
- `Volumes` — Se será realizado o processo de montagem e registros de volumes;
- `Etiqueta` — Se será realizado o processo de impressão de etiquetas por volume (picking list);
- `Composicao` — Se será realizada a busca do pedido para conferência através da onda ou composição dos pedidos;

> ATENÇÃO → Não é possível informar `Volumes` e `Etiqueta` iguais a S ao mesmo tempo (mensagem **Vol/Etiqueta n possivel**). Com `Etiqueta` igual a S o `Local ETIQUETA` é obrigatório (mensagem **Local Imp em branco**).

Informar o pedido a ser conferido:

<p align="center">
  <img src="imagens/03informarpedido.png" alt="Conferência 1PN"><br>
  <sub><b>Figura 3</b></sub>
</p>

- Com o parâmetro `MV_XCHCHVE` ativo, o campo aceita também a **chave da NFe (44 dígitos)**. O sistema localiza o cliente pelo CNPJ da chave e o pedido pelo número da nota (`C5_PEDSEP` ou `C5_NUMCTR`);
- Com `Etiqueta` igual a S, também é solicitado o campo `Total Volumes`.

#### Validações do pedido

Ao informar o pedido, o sistema verifica:

| Verificação | Mensagem |
|---|---|
| Pedido existe na filial | **PEDIDO N ENCONTRADO** |
| Pedido liberado (`C5_LIBEROK`) | **PEDIDO INDISPONIVEL** |
| Todas as tarefas do WMS executadas, separação finalizada, tarefa de conferência pendente e todos os itens com serviço de WMS | **PEDIDO INDISPONIVEL** |
| Pedido ainda não está em romaneio | **PEDIDO JA ROMANEIO** |
| Pedido com produto de montagem (kit) já aprovado (`C5_XAPROVA`) | **\<pedido\> produtos com montagem e nao aprovado** |
| Usuário não é o mesmo que coletou as séries do pedido | **Mesmo usuario da coleta de S/N!** |
| Conferência do pedido não está bloqueada | **Conferencia do pedido bloqueada!** |

#### Pedido Full (Mercado Livre)

Se o pedido possuir etiquetas do ML Full cadastradas, será apresentada a mensagem **Pedido full localizado** e solicitado o campo `Local Eti Full` (fila de impressão). A cada unidade conferida é impressa a etiqueta Full do produto.

#### Recuperar conferência anterior

Quando `Volumes` e `Etiqueta` estão iguais a N, cada unidade conferida é gravada no **Registro de conferencia**. Se o pedido já tiver conferência iniciada, será apresentada a mensagem **PEDIDO JA INICIADO** e a pergunta `Recuperar conf anterior?`:

- `Sim` — continua de onde parou, com os produtos e séries já conferidos;
- `Nao` — solicita digitar **CONFIRMA** para apagar as conferências anteriores e iniciar do zero. Qualquer outro texto volta para a tela de pedido.

Informar o código de barras do produto a ser conferido:

<p align="center">
  <img src="imagens/04informarproduto.png" alt="Conferência 1PN"><br>
  <sub><b>Figura 4</b></sub>
</p>

#### Leituras aceitas no campo Produto

| Leitura | Como funciona |
|---|---|
| Código de barras (EAN) | Localiza pelo `B1_CODBAR` |
| Código CLAC | Localiza pelo `B1_CODCLAC` |
| DUN-14 (14 dígitos) | Converte para o EAN-13 do produto e soma a quantidade da embalagem conforme o dígito indicador (`B1_XCONV1` a `B1_XCONV9`) |
| DUN cadastrado | Localiza pelo cadastro de DUN e multiplica a quantidade pela quantidade da embalagem |
| Padrão Electrolux (31 caracteres) | Localiza o produto pelo código do fornecedor (cadastro ZA3) e já usa a leitura como número de série – ver [Série Electrolux](#série-electrolux-leitura-composta) |
| QR Code | O campo aceita até 130 caracteres |

O produto precisa ter amarração **Produto x Cliente** e estar no pedido. Quando dois produtos têm o mesmo código de barras, é considerado o produto do pedido que ainda tem quantidade a conferir.

Com o parâmetro `MV_XCHIQTD` ativo é solicitado também o campo `Quantidade`.

Se a quantidade conferida passar da quantidade do pedido, será apresentada a mensagem **QUANTIDADE EXCEDIDA** com a pergunta `Continuar?`. O aviso é feito uma vez por conferência.

Para consultar os produtos já conferidos pressione `Ctrl + Q`

<p align="center">
  <img src="imagens/05ctrlc.png" alt="Conferência 1PN"><br>
  <sub><b>Figura 5</b></sub>
</p>

Após a conferência realizada com sucesso informar a quantidade de volumes:

<p align="center">
  <img src="imagens/06informandovolume.png" alt="Conferência 1PN"><br>
  <sub><b>Figura 6</b></sub>
</p>

#### Conferência por composição/onda

Ao acessear a rotina de conferência 1pn e informar o campo `Composicao` igual a S, será solicitado a onda ou o pedido base:

<p align="center">
  <img src="imagens/07informarondacompisicao.png" alt="Conferência 1PN"><br>
  <sub><b>Figura 7</b></sub>
</p>

Se localizado um pedido para a onda ou com a composição do pedido base informado, o sistema irá atribuir o pedido ao usuário logado e apresentá-lo para conferência na tela do usuário.

> ATENÇÃO → Serão atribuidos apenas pedidos no status A CONFERIR sem recurso humano atribuído ou com o recurso humano do usuário logado, a ordem para atribuição do pedido seguirá: Data do pedido, Prioridade (configurada no cadastro GrupoXCampanha), Campanha.

Durante a conferência por composição, pressione `Ctrl + T` para consultar a composição (produtos e quantidades) e o número da onda aparece no rodapé da tela. Quando não houver mais pedidos, é apresentada a mensagem **Nunhum encontrado para onda/composicao ESC para sair**.

💡 Sugestão: Acessar o monitor `Similares` no Annalisa para obter a quantidade de pedidos e os pedidos de uma mesma composição.

Pedidos de mesma composição são pedidos com os mesmos produtos e quantidades.

<p align="center">
  <img src="imagens/10monitropedidosimilares.png" alt="Conferência 1PN"><br>
  <sub><b>Figura 8</b></sub>
</p>

---

## 4. Conferência com números de série

### Quando a série é solicitada

O número de série é solicitado após a leitura do produto quando:

- o parâmetro `MV_XCHINSR` está ativo **ou** o cliente está no parâmetro `MV_XSNCLIA`; **e**
- o produto exige série (`B1_XNUMSER = S`); **e**
- o pedido **não** foi liberado para sair sem série (`C5_XLIBSN = S`).

### Tipos de coleta

| Tipo | Quando | Tela |
|---|---|---|
| Número de série | Produto com `B1_XNUMSER = S` | `Num Serie` (e `Prefixo`, quando o produto não tem início de série cadastrado) |
| Service Tag | Produto x Cliente com `ZAE_STAG = S` | `Service Tag` — sempre com 7 caracteres |
| IMEI | Produto com `B1_XEMAI = 1` | `IMEI 1` e `IMEI 2` |
| Padrão Electrolux | Leitura de 31 caracteres | A própria leitura do produto já é usada como série (ver abaixo) |

Para sair da tela de série sem registrar a unidade, pressione `ESC`. Para consultar as séries já coletadas, pressione `Ctrl + S`.

### Série Electrolux (leitura composta)

Para clientes do padrão Electrolux, a etiqueta do produto traz um código de **31 caracteres** que já é o número de série completo e contém o código do produto do fornecedor. Com uma única leitura no campo `Produto`, o sistema identifica o produto e registra a série.

**Pré-requisitos de cadastro:**

- Cliente com o campo `A1_XINIPRO` (prefixo do código do produto) preenchido e com o CNPJ (`A1_CGC`) cadastrado;
- Cadastro **Produto x Fornecedor (ZA3)** com: cliente e loja do pedido, CNPJ do cliente, código do produto no fornecedor (`ZA3_CODFOR`) e código do produto do cliente (`ZA3_CODCLI`);
- Produto cadastrado com o código **A1_XINIPRO + ZA3_CODCLI** e com código de barras (`B1_CODBAR`) preenchido;
- Produto com amarração Produto x Cliente e marcado para exigir série.

**Como a leitura é decomposta:**

| Etapa | O que o sistema faz |
|---|---|
| 1. Leitura | O conferente lê a etiqueta Electrolux (31 caracteres) no campo Produto |
| 2. Código do fornecedor | Extrai as **posições 11 a 19** (9 caracteres) da leitura |
| 3. Produto x Fornecedor | Busca no cadastro ZA3 pelo cliente + loja + CNPJ do cliente + código do fornecedor e obtém o `ZA3_CODCLI` |
| 4. Produto Protheus | Monta o código `A1_XINIPRO + ZA3_CODCLI` e localiza o produto |
| 5. Série | Guarda a leitura inteira (31 caracteres) como número de série e segue a conferência pelo código de barras do produto |

Exemplo: na leitura `XXXXXXXXXX123456789YYYYYYYYYYYY`, o código do fornecedor é `123456789`; com `A1_XINIPRO` = `ELX` e `ZA3_CODCLI` = `ABC01`, o produto localizado é `ELXABC01` e a série gravada é a leitura completa.

> ATENÇÃO → A tela de série não é apresentada: a série lida passa pelas mesmas validações abaixo (início, quantidade de caracteres, série em outro pedido, entrada etc.). Se alguma validação falhar, a série passa a ser solicitada manualmente na tela `Num Serie`. Por isso, se o produto tiver quantidade de caracteres de série cadastrada, ela deve ser 31.

> ATENÇÃO → Se o código do fornecedor não for encontrado no ZA3, ou o produto não existir ou estiver sem código de barras, a leitura é tratada como um código de barras comum e normalmente resulta em **Produto N encontrado**. Nesse caso, verifique o cadastro ZA3 e o produto.

> OBSERVAÇÃO → Se o produto não exigir série, a leitura identifica apenas o produto e a série não é gravada.

### Validações da série

| Validação | Mensagem |
|---|---|
| Série não informada | **INFORME S/N** / **INFORME IMEI** |
| Foi lido o código do produto, o código de barras ou o código do produto do cliente no lugar da série | **COLETADO PRODUTO** / **COLETADO PRODUTO CLIENTE** |
| Série não começa com o início cadastrado (`B1_XINISER`) ou com o prefixo informado | **INICIO INVALIDO** |
| Quantidade de caracteres diferente da cadastrada no produto | **QTD CARACTERES** / **QTD CARACTERES IMEI 1** / **QTD CARACTERES IMEI 2** |
| Menos caracteres que o mínimo (`MV_XMINCAR`) | **S/N Invalido (MIN)** |
| Série já coletada nesta conferência | **S/N JA COLETADO** |
| Service Tag inválida | **Service Tag N coletado** |
| Série registrada em outro pedido ainda não baixado, dentro do prazo do `MV_XDIASSN` | **Serie em outro pedido** |
| Série sem registro de entrada (quando `MV_XSNLD` ativo, cliente no `MV_XSNCVLD` ou produto com `B1_XSERIEE = E`) | **Entrada Serie nao encontrada** |

### Conferência com séries pré-coletadas

Quando as séries do pedido já foram coletadas e **validadas** antes da conferência (registros de série do pedido com status validado e na mesma quantidade do pedido), a conferência não pede as séries novamente:

1. Ler o código de barras do produto;
2. Informar a `Quantidade` conferida (de 1 a 1000 — mensagem **QUANTIDADE INVALIDA (MAX 1000)**);
3. O sistema associa automaticamente as séries pré-coletadas às unidades conferidas.

> ATENÇÃO → Se o pedido tiver séries coletadas mas ainda não validadas, é apresentada a mensagem **SERIES NAO VALIDADAS** e as séries devem ser coletadas na conferência.

> ATENÇÃO → O usuário que coletou as séries do pedido não pode realizar a conferência desse pedido (mensagem **Mesmo usuario da coleta de S/N!**).

### Validação final das séries

Com o parâmetro `MV_XALTSER` ativo, antes de finalizar o sistema verifica se:

- a quantidade de séries coletadas é igual à quantidade dos produtos que exigem série;
- as Service Tags têm 7 caracteres e misturam letras e números;
- não há série repetida no pedido.

Se alguma verificação falhar, é apresentada a mensagem **Numeros Series divergentes** e a conferência não é finalizada.

Ao finalizar, as séries são gravadas no cadastro de números de série (vinculadas ao pedido) e no item do pedido.

---

## 5. Finalização da conferência

A conferência é finalizada automaticamente quando os produtos e quantidades conferidos ficam iguais aos do pedido:

- com `MV_X1PNBUS` ativo, a verificação só é feita depois que todos os produtos do pedido foram lidos;
- com `MV_X1PNESC` ativo, a verificação só é feita quando o usuário pressiona `ESC` e escolhe `Encerrar`. Se houver diferença, é apresentada a mensagem **Divergencia na conferencia**.

Ao finalizar, é solicitada a quantidade de volumes (Figura 6):

- o valor sugerido é o total de volumes informado/fechado ou o volume já gravado no pedido;
- o volume deve ser maior que zero e não pode passar do `MX_XVOLMAX` (mensagem **Volume MAX**);
- para clientes que informam embalagem (`ZCI_INFEMB = S`), o volume deve ser igual à quantidade de volumes fechados;
- para clientes configurados no `INFORMAPESOCONF1PN`, são solicitados também `Peso Liquido` e `Peso Bruto` (sugeridos pelo cálculo do pedido).

Depois do volume, o sistema executa, conforme configuração:

| Etapa | Condição |
|---|---|
| Envia pedido e nota para a Infracommerce (mensagem **ERRO INFRACOMMERCE** em caso de falha) | Cliente no `MV_XCLINFR` |
| Imprime a etiqueta do pedido | `Local ETIQUETA` informado e cliente fora do `MV_XCLINFR` |
| Imprime a DANFE (todas as notas recebidas pela API; avisa **Pedido com N NFs** quando houver mais de uma) | `Local DANFE` informado e cliente fora do `MV_XNAODNF` |
| Imprime a etiqueta DANFE simplificada | Cliente no `MV_XETDNFA` |
| Imprime os documentos da Api Documentos | `MV_XCONDOC` ativo e alguma fila informada |
| Registra o último volume e imprime o picking list | `Volumes` igual a S |
| Envia para a Ambar (Atom) | Cliente no `MV_XABCCLI` |
| Imprime etiqueta dos Correios (Vipp) | Cliente no `MV_XCONVIP` e transportadora no `MV_XIDCORR` |
| Imprime etiqueta da Total Express | Cliente no `MV_XCONTOT` e transportadora no `MV_XIDTOTA` |

Quando nenhuma fila de impressão é informada, é apresentada a mensagem **Finalizado!**. Após a finalização a tarefa de conferência é encerrada, o pedido passa para o status **CONFERIDO** e a tela volta para o próximo pedido.

---

## 6. Modalidades Volumes e Etiqueta

### Volumes = S

Os produtos são conferidos por volume. Para fechar um volume, pressione `ESC` e escolha `Fechar volume`:

- para clientes com `ZCI_INFEMB = S`, é solicitado o campo `Bar Embalagem` (código de barras da embalagem cadastrada para o cliente — mensagem **EMBALAGEM INVALIDA** se não encontrada);
- para os demais, o volume é registrado e o picking list do volume é impresso no `Local ETIQUETA`.

Para sair do pedido, pressione `ESC` e escolha `Sair`.

### Etiqueta = S

É informado o `Total Volumes` junto com o pedido. A cada `ESC` + `Fechar volume` é impressa a etiqueta do volume. Na leitura de um DUN cadastrado, cada caixa lida já gera a etiqueta do seu volume.

> ATENÇÃO → Nas modalidades Volumes e Etiqueta as conferências não são gravadas para recuperação posterior.

---

## 7. Bloqueio e desbloqueio da conferência

Com o parâmetro `MV_XBLQCONF` ativo, a conferência do pedido é **bloqueada** quando ocorre:

- leitura de produto que não pertence ao pedido (**PRODUTO N PEDIDO**);
- quantidade excedida confirmada (**QUANTIDADE EXCEDIDA**);
- divergência ao finalizar (**Divergencia na conferencia**);
- séries divergentes (**Numeros Series divergentes**).

O pedido bloqueado não pode ser conferido (mensagem **Conferencia do pedido bloqueada!**) até ser desbloqueado.

Para desbloquear, acesse no coletor a rotina **desbConf**, informe o `Pedido` e confirme. Apenas usuários cadastrados no parâmetro `MV_XUSREXC` podem desbloquear (mensagem **Usuario sem permissao!**). Ao final é apresentada a mensagem **Conferencia desbloqueada com sucesso**.

---

## 8. Teclas de atalho

| Tecla | Função |
|---|---|
| `Ctrl + Q` | Consulta os produtos já conferidos |
| `Ctrl + S` | Consulta as séries já coletadas |
| `Ctrl + T` | Consulta a composição do pedido (apenas na conferência por composição/onda) |
| `ESC` | Sai da tela atual; nas modalidades Volumes/Etiqueta abre a opção `Fechar volume`; com `MV_X1PNESC` abre a opção `Encerrar` |

---

## 9. Mensagens da conferência

| Mensagem | Significado / o que fazer |
|---|---|
| **PEDIDO N ENCONTRADO** | Pedido não existe na filial. Conferir o número digitado |
| **PEDIDO INDISPONIVEL** | Pedido não liberado ou com tarefas de WMS pendentes. Verificar no monitor de serviços |
| **PEDIDO JA ROMANEIO** | Pedido já está em romaneio |
| **PEDIDO JA INICIADO** | Já existe conferência gravada para o pedido |
| **Produto N encontrado** | Código lido não localizado ou sem amarração Produto x Cliente |
| **PRODUTO N PEDIDO** | Produto não pertence ao pedido |
| **QUANTIDADE EXCEDIDA** | Quantidade conferida maior que a do pedido |
| **SERIES NAO VALIDADAS** | Séries pré-coletadas ainda não validadas |
| **Serie em outro pedido** | Série já registrada em outro pedido ainda não baixado |
| **Numeros Series divergentes** | Quantidade de séries diferente, Service Tag inválida ou série duplicada |
| **Divergencia na conferencia** | Produtos/quantidades conferidos diferentes do pedido |
| **ERRO AO FINALIZAR** | A tarefa de conferência já tinha sido finalizada |
| **Volume invalido** / **Volume MAX** | Volume zerado, acima do máximo ou diferente dos volumes fechados |

Todas as mensagens ficam registradas no **Log de conferencia** (seção 10).

---

## 10. Informações adicionais

Todos os erros e mensagens apresentadas ao usuário no momento da conferência do pedido ficam registradas e estão disponíveis para consulta no Protheus através do cadastro `Log de conferencia`:

<p align="center">
  <img src="imagens/08logdeconferencia.png" alt="Conferência 1PN"><br>
  <sub><b>Figura 9</b></sub>
</p>

As conferências registradas no momento da conferência ficam disponíveis para consulta no Protheus através do cadastro `Registro de conferencia`:

<p align="center">
  <img src="imagens/09registroconferencia.png" alt="Conferência 1PN"><br>
  <sub><b>Figura 10</b></sub>
</p>

---

[⬅ Voltar ao índice](../../README.md)

<p align="center">
  <img src="../../imagens/logo-lisa.png" alt="Lisa" width="110"><br>
  <sub>Lisa Logística Integrada Sulamericana · Tecnologia da Informação</sub>
</p>
