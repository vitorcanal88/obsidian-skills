---
title: POP-02 - Cotação e Envio de Pedido de Compra
tags:
  - pop
  - compras
  - cotação
  - pedido-de-compra
status: ativo
version: "1.0"
date: 2026-04-06
owner: Setor de Compras
---

# POP-02 — Cotação e Envio de Pedido de Compra

> [!info] Objetivo
> Garantir que toda compra seja precedida de pesquisa de preço com no mínimo três fornecedores, assegurando a melhor relação custo-benefício, e que o pedido de compra seja formalizado e enviado corretamente ao fornecedor escolhido.

---

## 1. Escopo

Aplica-se a todas as compras de materiais, insumos e serviços originadas de requisições aprovadas, conforme [[POP-01-Recebimento-Requisicao|POP-01]].

## 2. Responsáveis

| Papel | Responsabilidade |
|---|---|
| Comprador | Realizar cotações e emitir o pedido de compra |
| Gestor de Compras | Aprovar pedidos acima do limite estabelecido |
| Financeiro | Validar disponibilidade de verba (quando exigido) |

## 3. Pré-requisitos

- Requisição de compra validada e aprovada ([[POP-01-Recebimento-Requisicao|POP-01]])
- Cadastro de fornecedores atualizado no sistema
- Limite de alçada definido (valor máximo aprovado sem escalada)
- Acesso ao sistema de emissão de pedidos de compra

---

## 4. Procedimento Passo a Passo

### 4.1 — Pesquisa e Seleção de Fornecedores

1. Consultar o cadastro de fornecedores homologados para o item/serviço solicitado.
2. Selecionar no mínimo **3 fornecedores** para cotação.
3. Para fornecedores novos, verificar se há necessidade de homologação prévia antes de incluir na cotação.

> [!warning] Atenção
> ==Compras com apenas um fornecedor devem ser justificadas formalmente== (exclusividade técnica, urgência comprovada ou valor abaixo do limite mínimo de pesquisa), com aprovação do gestor.

### 4.2 — Envio da Solicitação de Cotação

1. Preparar o Pedido de Cotação (RFQ) com:
   - Especificação técnica completa do item/serviço
   - Quantidade desejada
   - Prazo de entrega necessário
   - Local de entrega
   - Prazo para retorno da cotação
2. Enviar o RFQ para os fornecedores selecionados por e-mail ou sistema.
3. Registrar a data de envio e o prazo de retorno esperado.

> [!tip] Boas Práticas
> Defina um prazo padrão para retorno das cotações (ex.: ==48 horas para compras normais, 24 horas para urgências==). Isso disciplina o processo e evita atrasos.

### 4.3 — Recebimento e Análise das Cotações

1. Aguardar o retorno das propostas dentro do prazo estabelecido.
2. Registrar todas as propostas recebidas em planilha ou sistema comparativo, incluindo:
   - Nome do fornecedor
   - Preço unitário e total
   - Prazo de entrega
   - Condições de pagamento
   - Validade da proposta
   - Observações técnicas
3. Analisar a melhor proposta considerando:
   - Menor preço (com qualidade equivalente)
   - Prazo de entrega compatível com a necessidade
   - Condições de pagamento e impacto financeiro
   - Histórico do fornecedor (qualidade e cumprimento de prazos)

> [!tip] Boas Práticas
> Preço mais baixo nem sempre é a melhor escolha. Considere o **custo total de propriedade**: frete, qualidade, prazo de pagamento e histórico de atendimento do fornecedor.

### 4.4 — Aprovação da Proposta

1. Selecionar o fornecedor vencedor com base na análise comparativa.
2. Documentar a justificativa da escolha no sistema ou formulário específico.
3. Verificar o valor total do pedido em relação ao limite de alçada:
   - **Dentro do limite**: comprador aprova e emite o pedido.
   - **Acima do limite**: encaminhar para aprovação do gestor de compras.
   - **Acima do limite do gestor**: escalar para diretoria ou conforme política interna.

> [!danger] Bloqueio
> ==Nenhum pedido de compra pode ser emitido sem aprovação na alçada correspondente==. O descumprimento pode resultar em não pagamento ao fornecedor e responsabilização do comprador.

### 4.5 — Emissão do Pedido de Compra

1. Emitir o Pedido de Compra (PC) no sistema com as informações do fornecedor vencedor:
   - Número do pedido (sequencial e único)
   - Dados do fornecedor (razão social, CNPJ, contato)
   - Descrição detalhada do item/serviço
   - Quantidade, unidade e preço unitário
   - Valor total
   - Prazo e local de entrega
   - Condições de pagamento
   - Número da requisição de origem
2. Vincular o PC à requisição de compra correspondente no sistema.
3. Gerar o PDF do pedido para envio ao fornecedor.

### 4.6 — Envio ao Fornecedor e Confirmação

1. Enviar o Pedido de Compra ao fornecedor por e-mail ou sistema integrado.
2. Solicitar confirmação formal de recebimento e aceitação do pedido.
3. Registrar no sistema a data de envio e a confirmação do fornecedor.
4. Comunicar ao solicitante que o pedido foi emitido, informando prazo previsto de entrega.

> [!warning] Atenção
> ==Aguarde a confirmação do fornecedor antes de considerar o pedido como aceito==. Em caso de não retorno em 24h, realizar contato por telefone e registrar a tentativa.

---

## 5. Checklist — Cotação e Pedido de Compra

### Pesquisa de Fornecedores
- [ ] Cadastro de fornecedores consultado
- [ ] Mínimo de 3 fornecedores selecionados para cotação
  - [ ] Fornecedores novos: homologação verificada
- [ ] Justificativa registrada se menos de 3 cotações (com aprovação do gestor)

### Envio da Solicitação de Cotação (RFQ)
- [ ] RFQ elaborado com especificação completa
  - [ ] Descrição técnica do item/serviço
  - [ ] Quantidade e unidade de medida
  - [ ] Prazo de entrega necessário
  - [ ] Local de entrega
  - [ ] Prazo para retorno da cotação
- [ ] RFQ enviado a todos os fornecedores selecionados
- [ ] Data de envio e prazo de retorno registrados no sistema

### Análise Comparativa
- [ ] Propostas recebidas registradas no quadro comparativo
  - [ ] Preço unitário e total de cada proposta
  - [ ] Prazo de entrega de cada fornecedor
  - [ ] Condições de pagamento de cada proposta
  - [ ] Observações técnicas anotadas
- [ ] Análise considerou preço, prazo, pagamento e histórico do fornecedor
- [ ] Fornecedor vencedor selecionado com justificativa documentada

### Aprovação
- [ ] Valor do pedido verificado em relação ao limite de alçada
- [ ] Aprovação obtida no nível correspondente (comprador / gestor / diretoria)
- [ ] Aprovação registrada no sistema com nome e data do aprovador

### Emissão do Pedido de Compra
- [ ] Pedido de Compra emitido no sistema com número único
- [ ] Todos os campos preenchidos corretamente
  - [ ] Dados completos do fornecedor (razão social, CNPJ)
  - [ ] Descrição, quantidade e preço unitário
  - [ ] Valor total
  - [ ] Prazo e local de entrega
  - [ ] Condições de pagamento
  - [ ] Número da requisição de origem vinculado
- [ ] PDF do pedido gerado

### Envio e Confirmação
- [ ] Pedido de Compra enviado ao fornecedor
- [ ] Confirmação de recebimento e aceitação obtida do fornecedor
- [ ] Data de envio e confirmação registradas no sistema
- [ ] Solicitante comunicado sobre emissão do pedido e prazo previsto de entrega

---

## 6. Fluxo do Processo

```
[[POP-01-Recebimento-Requisicao|Requisição Aprovada]] → Pesquisa de Fornecedores → Envio de RFQ → Análise → Aprovação → Emissão do PC → Envio ao Fornecedor → [[POP-03-Recebimento-Compra|Recebimento]]
```

---

## 7. Documentos Relacionados

- [[POP-01-Recebimento-Requisicao|POP-01 — Recebimento de Requisição de Compra]]
- [[POP-03-Recebimento-Compra|POP-03 — Recebimento da Compra]]
