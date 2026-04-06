---
title: POP-01 - Recebimento de Requisição de Compra
tags:
  - pop
  - compras
  - requisição
status: ativo
version: "1.0"
date: 2026-04-06
owner: Setor de Compras
---

# POP-01 — Recebimento de Requisição de Compra

> [!info] Objetivo
> Padronizar o recebimento e a validação de requisições de compra, garantindo que somente solicitações completas, justificadas e aprovadas avancem para o processo de cotação.

---

## 1. Escopo

Aplica-se a todas as requisições de compra de materiais, insumos e serviços recebidas pelo setor de Compras, independentemente da área solicitante.

## 2. Responsáveis

| Papel | Responsabilidade |
|---|---|
| Solicitante | Preencher e enviar a requisição |
| Comprador | Receber, validar e registrar a requisição |
| Gestor / Chefia | Aprovar a requisição antes do envio |

## 3. Pré-requisitos

- Formulário de Requisição de Compra disponível ([[POP-02-Cotacao-Pedido-Compra|ver próxima etapa]])
- Acesso ao sistema de gestão (ERP/planilha de controle)
- Orçamento disponível ou aprovação prévia de verba

---

## 4. Procedimento Passo a Passo

### 4.1 — Recebimento da Requisição

1. Receber a requisição de compra via sistema, e-mail ou formulário físico.
2. Verificar se o documento está devidamente identificado (número, data, área solicitante).
3. Confirmar se o solicitante possui autorização para realizar requisições.

> [!warning] Atenção
> Requisições recebidas sem identificação do solicitante ou sem data ==não devem ser processadas==. Retornar ao solicitante para correção.

### 4.2 — Validação dos Dados

1. Verificar se todos os campos obrigatórios foram preenchidos:
   - Descrição detalhada do item/serviço
   - Quantidade e unidade de medida
   - Justificativa da necessidade
   - Data necessária de entrega
   - Centro de custo ou projeto vinculado
2. Checar se a especificação é suficiente para realizar cotação.
3. Em caso de dúvidas, contatar o solicitante para esclarecimentos.

> [!tip] Boas Práticas
> Solicite ao solicitante referências técnicas ou modelos de produtos similares já utilizados. Isso agiliza a cotação e reduz retrabalho.

### 4.3 — Aprovação pela Chefia

1. Encaminhar a requisição ao gestor responsável pela área solicitante para aprovação.
2. Aguardar retorno com aprovação formal (assinatura, e-mail ou aprovação no sistema).
3. Registrar a data e o nome do aprovador.

> [!warning] Atenção
> ==Requisições sem aprovação do gestor responsável não devem avançar para cotação==, independentemente da urgência relatada.

### 4.4 — Classificação e Abertura no Sistema

1. Classificar a requisição por prioridade:
   - **Urgente**: necessidade em até 48h — comunicar ao comprador responsável imediatamente.
   - **Normal**: prazo superior a 48h — seguir fluxo padrão.
2. Registrar a requisição no sistema de controle com número único e sequencial.
3. Preencher: data de abertura, solicitante, item, quantidade, prazo, aprovador e status.
4. Anexar o formulário original (digital ou escaneado) ao registro.

### 4.5 — Notificação ao Solicitante

1. Confirmar o recebimento ao solicitante com o número da requisição gerada.
2. Informar o prazo estimado para retorno (cotação/pedido).

> [!tip] Boas Práticas
> Mantenha o solicitante informado sobre o andamento. Comunicação proativa evita cobranças repetidas e melhora a percepção do setor.

---

## 5. Checklist — Recebimento de Requisição

Use esta lista a cada requisição recebida:

### Recebimento e Identificação
- [ ] Requisição recebida pelo canal correto (sistema / e-mail / formulário)
- [ ] Documento identificado com número, data e área solicitante
- [ ] Solicitante possui autorização para requisitar compras

### Validação dos Dados
- [ ] Descrição do item/serviço está clara e completa
- [ ] Quantidade e unidade de medida informadas
- [ ] Justificativa da necessidade preenchida
- [ ] Data necessária de entrega indicada
- [ ] Centro de custo ou projeto vinculado identificado
- [ ] Especificação suficiente para realizar cotação
  - [ ] Referências técnicas ou modelos indicados (quando aplicável)

### Aprovação
- [ ] Requisição encaminhada ao gestor para aprovação
- [ ] Aprovação formal recebida (assinatura / e-mail / sistema)
- [ ] Nome e data do aprovador registrados

### Abertura no Sistema
- [ ] Prioridade classificada (Urgente / Normal)
- [ ] Requisição registrada no sistema com número único
- [ ] Todos os campos do sistema preenchidos corretamente
- [ ] Documento original anexado ao registro

### Notificação
- [ ] Solicitante notificado com o número da requisição
- [ ] Prazo estimado de retorno informado ao solicitante

---

## 6. Fluxo do Processo

```
Recebimento → Validação → Aprovação → Abertura no Sistema → Notificação → [[POP-02-Cotacao-Pedido-Compra|Cotação]]
```

---

## 7. Documentos Relacionados

- [[POP-02-Cotacao-Pedido-Compra|POP-02 — Cotação e Envio de Pedido de Compra]]
- [[POP-03-Recebimento-Compra|POP-03 — Recebimento da Compra]]
