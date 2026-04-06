---
title: POP-03 - Recebimento da Compra
tags:
  - pop
  - compras
  - recebimento
  - estoque
  - nota-fiscal
status: ativo
version: "1.0"
date: 2026-04-06
owner: Setor de Compras / Almoxarifado
---

# POP-03 — Recebimento da Compra

> [!info] Objetivo
> Garantir que todos os materiais e serviços adquiridos sejam recebidos, conferidos e registrados corretamente, assegurando conformidade com o Pedido de Compra emitido e a qualidade exigida.

---

## 1. Escopo

Aplica-se ao recebimento físico de materiais e à atestação de serviços, originados de Pedidos de Compra emitidos conforme [[POP-02-Cotacao-Pedido-Compra|POP-02]].

## 2. Responsáveis

| Papel | Responsabilidade |
|---|---|
| Almoxarife / Recebedor | Receber fisicamente, conferir e registrar os itens |
| Comprador | Acompanhar o recebimento e tratar divergências |
| Solicitante | Atestar qualidade técnica (quando necessário) |
| Financeiro / Contas a Pagar | Processar a Nota Fiscal após aprovação do recebimento |

## 3. Pré-requisitos

- Pedido de Compra emitido e confirmado pelo fornecedor ([[POP-02-Cotacao-Pedido-Compra|POP-02]])
- Cópia do Pedido de Compra disponível no momento do recebimento
- Acesso ao sistema para registro de entrada
- Área física de recebimento disponível e organizada

---

## 4. Procedimento Passo a Passo

### 4.1 — Recebimento Físico da Mercadoria / Atestação de Serviço

**Para materiais e produtos:**

1. Receber o entregador e solicitar a Nota Fiscal (NF) antes de assinar qualquer documento.
2. Verificar se a NF está endereçada corretamente à empresa (razão social e CNPJ).

> [!danger] Bloqueio
> ==Nunca assine o canhoto de entrega ou qualquer documento antes de conferir os itens recebidos==. A assinatura implica aceite das condições entregues.

**Para serviços:**

1. Confirmar com o prestador a conclusão dos serviços.
2. Verificar se o escopo executado corresponde ao contratado no Pedido de Compra.
3. Solicitar ao prestador nota fiscal de serviços (NFS-e) ou fatura.

### 4.2 — Conferência da Nota Fiscal x Pedido de Compra

1. Localizar o Pedido de Compra correspondente no sistema usando o número informado na NF ou previamente agendado.
2. Conferir item a item:
   - Descrição do produto/serviço corresponde ao PC?
   - Quantidade entregue confere com a quantidade pedida?
   - Preço unitário e total correspondem ao PC?
   - Condições de pagamento estão de acordo com o combinado?
3. Verificar a validade e autenticidade da Nota Fiscal (chave de acesso SEFAZ, quando aplicável).

> [!warning] Atenção
> Em caso de divergência de preço, quantidade ou descrição entre a NF e o PC, ==não efetue o recebimento formal==. Contate imediatamente o comprador responsável.

### 4.3 — Inspeção Quantitativa e Qualitativa

**Inspeção Quantitativa:**

1. Contar fisicamente todos os itens recebidos.
2. Comparar com a quantidade indicada na NF e no PC.
3. Verificar se embalagens estão íntegras e sem sinais de avaria.

**Inspeção Qualitativa:**

1. Verificar se os itens correspondem à especificação técnica do pedido (modelo, marca, referência).
2. Checar validade, lote ou número de série quando aplicável.
3. Para itens que exigem avaliação técnica, acionar o solicitante ou responsável técnico para atestar a qualidade.

> [!warning] Atenção
> Avarias identificadas na embalagem devem ser ==anotadas no canhoto de entrega antes da assinatura== com a descrição da não conformidade observada.

> [!tip] Boas Práticas
> Fotografe itens com avarias ou divergências antes de qualquer movimentação. O registro fotográfico é fundamental para acionar o seguro ou contestar cobranças junto ao fornecedor.

### 4.4 — Tratamento de Não Conformidades

Utilize este fluxo em caso de divergências:

| Situação | Ação |
|---|---|
| Quantidade a menor | Registrar recebimento parcial; acionar comprador para cobrança do saldo |
| Quantidade a maior | Não receber o excedente; devolver ao entregador com anotação na NF |
| Item errado / divergente | Recusar o recebimento; acionar comprador para substituição |
| Avaria / dano | Registrar avaria; avaliar se o item pode ser aceito com desconto ou deve ser devolvido |
| NF com erro | Não efetuar o recebimento; solicitar ao fornecedor emissão de NF correta |

> [!danger] Bloqueio
> ==Itens recusados não devem ser armazenados no estoque==. Devem permanecer em área de quarentena identificada até a resolução da não conformidade.

### 4.5 — Registro no Sistema e Entrada em Estoque

1. Registrar a entrada no sistema de gestão (ERP/planilha), informando:
   - Número da NF e data de emissão
   - Número do Pedido de Compra vinculado
   - Fornecedor
   - Itens, quantidades e valores recebidos
   - Data e responsável pelo recebimento
   - Observações sobre não conformidades (se houver)
2. Dar entrada dos itens no estoque, alocando-os no local de armazenagem correto.
3. Atualizar o saldo de estoque no sistema.

> [!tip] Boas Práticas
> Realize a baixa no PC imediatamente após o recebimento. Pedidos com saldo em aberto por muito tempo dificultam o controle financeiro e geram inconsistências no sistema.

### 4.6 — Encaminhamento da Nota Fiscal para Pagamento

1. Dar o recebimento formal no sistema (ateste de recebimento).
2. Encaminhar a NF original ao setor Financeiro / Contas a Pagar com:
   - Cópia do Pedido de Compra
   - Comprovante de recebimento no sistema
   - Registro de não conformidades (se houver)
3. Informar ao solicitante que o material/serviço foi recebido e está disponível.

### 4.7 — Arquivamento

1. Arquivar cópia da NF, do Pedido de Compra e do comprovante de recebimento conforme política de guarda de documentos da empresa.
2. Fechar o Pedido de Compra no sistema (status: "Recebido" ou "Concluído").

---

## 5. Checklist — Recebimento da Compra

### Recebimento Físico
- [ ] Nota Fiscal solicitada e em mãos antes de assinar qualquer documento
- [ ] NF endereçada corretamente (razão social e CNPJ da empresa)
- [ ] Para serviços: escopo executado confirmado com o prestador

### Conferência NF x Pedido de Compra
- [ ] Pedido de Compra correspondente localizado no sistema
- [ ] Descrição dos itens/serviços confere com o PC
- [ ] Quantidade entregue confere com a quantidade do PC
- [ ] Preço unitário e total conferem com o PC
- [ ] Condições de pagamento conferem com o acordado
- [ ] Autenticidade da NF verificada (chave SEFAZ, quando aplicável)

### Inspeção Quantitativa
- [ ] Itens contados fisicamente
- [ ] Quantidade confere com NF e PC
- [ ] Embalagens íntegras e sem avarias visíveis

### Inspeção Qualitativa
- [ ] Itens correspondem à especificação técnica (modelo, marca, referência)
- [ ] Validade / lote / número de série verificados (quando aplicável)
- [ ] Atestado técnico do solicitante obtido (quando necessário)

### Tratamento de Não Conformidades (se houver)
- [ ] Avarias registradas e fotografadas antes de movimentar os itens
- [ ] Anotação de avaria ou divergência feita no canhoto antes de assinar
- [ ] Comprador notificado sobre a não conformidade
- [ ] Itens recusados alocados em área de quarentena identificada
- [ ] Providências de devolução / substituição iniciadas

### Registro no Sistema e Estoque
- [ ] Entrada registrada no sistema com todos os campos preenchidos
  - [ ] Número da NF e data
  - [ ] Número do PC vinculado
  - [ ] Fornecedor, itens, quantidades e valores
  - [ ] Data e responsável pelo recebimento
- [ ] Itens alocados no local correto de armazenagem
- [ ] Saldo de estoque atualizado no sistema
- [ ] Baixa realizada no Pedido de Compra

### Encaminhamento e Fechamento
- [ ] Recebimento formal atestado no sistema
- [ ] NF original encaminhada ao Financeiro com cópia do PC e comprovante
- [ ] Solicitante informado sobre disponibilidade do material/serviço
- [ ] Documentos arquivados conforme política de guarda
- [ ] Pedido de Compra fechado no sistema (status: Concluído)

---

## 6. Fluxo do Processo

```
[[POP-02-Cotacao-Pedido-Compra|Pedido de Compra Emitido]] → Recebimento Físico → Conferência NF x PC → Inspeção → Registro no Sistema → Entrada em Estoque → Encaminhamento NF → Fechamento do PC
```

---

## 7. Documentos Relacionados

- [[POP-01-Recebimento-Requisicao|POP-01 — Recebimento de Requisição de Compra]]
- [[POP-02-Cotacao-Pedido-Compra|POP-02 — Cotação e Envio de Pedido de Compra]]
