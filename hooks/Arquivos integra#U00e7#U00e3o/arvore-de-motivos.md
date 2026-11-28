# Árvore de Motivos de Chamado — LigueLead
> Revisada em 2026-04-24 com Beatriz Furtado
> Estrutura: **Tipo → Categoria → Subcategoria → Motivo**

---

## PROBLEMA

### Acesso e cadastro
- Erro ao criar conta
- Erro ao fazer login
- Conta bloqueada
- Erro ao trocar e-mail ou senha
- Falha na reativação de conta

### Crédito e cobrança
- Saldo incorreto
- Saldo insuficiente para envio
- Cobrança duplicada
- Compra errada
- Compra não autorizada

### Envios › Broadcast
> Aplica-se a todos os canais: SMS, SMS Flash, Ligação, Ligação com interação

- Não entregue
- Número específico não recebeu
- Ligação falhada
- Cobrado incorretamente
- Envio duplicado
- Envio iniciou sem gerar custo
- Status não atualizou
- Relatório incorreto
- Palavra bloqueada no conteúdo

### Envios › Flow
- Flow não inicia ou travou
- Erro em bloco específico
- Não consigo salvar o flow
- Não consigo editar o flow
- Canal não entrega dentro do flow (SMS / SMS Flash / Ligação / E-mail / WhatsApp)
- Integração não funcionando
- Instância WhatsApp não conectada
- Relatório incorreto ou pouco claro
- Cobrança errada no flow

### Financeiro
- Estorno prometido e não processado
- Abono não creditado na conta

### Gestão de Leads › Listas
- Erro no upload de lista (retornou zero leads)
- Erro na importação de arquivo (formatação)
- Não consigo adicionar tag a uma lista

### Gestão de Leads › Blocklist
- Blocklist não está funcionando

### Gestão de Leads › TAG
- Erro ao criar tag
- Lead não está sendo adicionado em uma tag

### Gestão de Leads › Ações em massa
- Erro ao adicionar tag em massa
- Erro ao remover tag em massa

### Integração e API › API
- Integração via API com erro

### Integração e API › Webhook
- Evento não encontrado na integração nativa
- Webhook configurado mas não está chegando

### Planos
- Cobrança errada do plano
- Cancelamento solicitado mas cobrança continua

---

## DÚVIDA

### Acesso e cadastro
- Termos de uso e políticas

### Envios › Broadcast
- Como funciona o Broadcast (SMS / SMS Flash / Ligação / Ligação com interação)
- Como interpretar relatório de envio

### Envios › Flow
- Como configurar um bloco
- Como usar integração no flow
- Como interpretar relatório do flow

### Gestão de Leads › Listas
- Por que a lista reduziu tanto após a higienização?

### Gestão de Leads › Blocklist
- Como adicionar números na blocklist

### Gestão de Leads › Envio internacional
- O sistema faz envio internacional?

### Integração e API › API
- Dúvidas sobre uso da API
- Onde encontro a documentação?

### Planos
- Quais funcionalidades estão incluídas no plano
- Diferença entre planos / Plano Free

---

## SOLICITAÇÃO

### Acesso e cadastro
- Criar conta
- Criar conta via API
- Reativação de conta

### Crédito e cobrança
- Troca de créditos
- Transferência de créditos
- Compra de créditos
- Liberar pós pago

### Envios
- Montagem de envio para cliente

### Financeiro
- Solicitar estorno — problema no envio ou plataforma
- Solicitar estorno — cobrança de plano (meses não utilizados)
- Emissão de NF
- Reenvio de NF

### Gestão de Leads › Blocklist
- Adicionar número na blocklist
- Remover número da blocklist

### Gestão de Leads › Listas
- Habilitar envio internacional

### Integração e API › API
- Criar conta de API

### Integração e API › Webhook
- Mapear nova integração (ferramenta ainda não disponível na plataforma)

### Planos
- Upgrade de plano
- Downgrade de plano
- Cancelamento de plano
- Liberação de plano cortesia

---

## REMOVIDOS DA ÁRVORE (viraram playbooks)

| Item removido | Motivo | Onde vai |
|---|---|---|
| "Rodar casinha" | É uma ação de resolução, não um motivo | Playbook: Crédito > Saldo incorreto |
| Estorno (resolução) | É consequência de problema no envio | Playbook: Envios > Broadcast/Flow > [problema de entrega] |
| Abono | Idem ao estorno | Playbook: Envios > Broadcast/Flow > [problema de entrega] |
| Produtos | Menos de 1% da base, sem chamados | Removido |
