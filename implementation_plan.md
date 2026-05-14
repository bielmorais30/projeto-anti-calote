# Plano Diretor: Sistema Anti-Calote

Este documento detalha a arquitetura, estratégia e especificações técnicas para o desenvolvimento do **Sistema Anti-Calote**, uma plataforma SaaS focada em automação financeira e recuperação de crédito para autônomos e PMEs.

---

## 1. Visão Geral do Projeto

### Objetivo
O **Sistema Anti-Calote** visa profissionalizar a cobrança de pequenos prestadores de serviço, eliminando o constrangimento da cobrança manual e reduzindo a inadimplência através de automação inteligente.

### Proposta de Valor
Transformar a gestão financeira de \"reativa\" (esperar o pagamento) para \"proativa\" (garantir o recebimento) através de réguas de cobrança multicanal.

### Diferenciais
- Integração nativa e humanizada via WhatsApp.
- Inteligência de dados para Score Financeiro de clientes.
- Facilidade extrema na geração de PIX dinâmico.

---

## 2. MVP Inicial (Minimum Viable Product)

### Funcionalidades Essenciais (Escopo Inicial)
- Cadastro de usuários (SaaS Multi-tenant).
- Cadastro de clientes e serviços/produtos.
- Geração de cobranças com data de vencimento.
- Integração com WhatsApp para envio de QR Code PIX.
- Dashboard básico de recebíveis e atrasos.
- Régua de cobrança simplificada (Notificação no dia e 2 dias após).

### Funcionalidades Futuras
- Antecipação de recebíveis.
- Cobrança via Cartão de Crédito e Boleto.
- IA para prever probabilidade de pagamento.
- Integração com ERPs externos.

---

## 3. Arquitetura do Sistema

O sistema será baseado em uma arquitetura de **Microsserviços Modulares** ou **Monolito Modular** (dependendo da carga inicial), totalmente conteinerizado.

### Componentes
1.  **Frontend Web**: Next.js (SSR/ISR) para performance e SEO.
2.  **Backend API**: NestJS (Node.js) com TypeScript para robustez.
3.  **Workers de Automação**: BullMQ (Redis) para processamento de filas de mensagens e agendamentos.
4.  **Serviço de WhatsApp**: Instância isolada gerenciando o `whatsapp-web.js`.
5.  **Banco de Dados**: PostgreSQL para dados relacionais e Redis para cache/filas.

### Estrutura Docker
O ambiente será orquestrado via `docker-compose`, separando as responsabilidades em redes internas seguras.

---

## 4. Tecnologias Recomendadas

| Camada | Tecnologia | Justificativa |
| :--- | :--- | :--- |
| **Frontend** | Next.js + React | Melhor DX, SEO e suporte a aplicações ricas. |
| **Backend** | NestJS | Arquitetura sólida baseada em injeção de dependência. |
| **Mobile** | React Native ou PWA | Reuso de lógica do frontend para custo-benefício. |
| **Banco de Dados** | PostgreSQL | Integridade referencial e suporte a JSONB. |
| **Cache/Filas** | Redis | Altíssima performance para controle de sessões e jobs. |
| **Integração WA** | whatsapp-web.js | Custo zero de API e maior flexibilidade de automação. |
| **Pagamentos** | Mercado Pago / Efí | APIs robustas para PIX dinâmico e Webhooks. |

---

## 5. Modelagem do Banco de Dados

### Entidades Principais
- **Users**: Admin do sistema (Autônomo/Empresa).
- **Tenants**: Configurações da conta, planos e limites.
- **Customers**: Dados dos clientes do usuário.
- **Invoices**: Cobranças geradas (valor, vencimento, status).
- **Payments**: Registros de transações e webhooks.
- **AutomationRules**: Configurações da régua de cobrança.
- **WhatsAppSessions**: Tokens e estados da conexão WA.

### Sugestão de Índices
- `invoices_due_date_idx` para busca rápida de cobranças do dia.
- `customers_tenant_id_idx` para isolamento de dados entre usuários.

---

## 6. Fluxos do Sistema

### Fluxo de Cobrança Automática
1. O Usuário cadastra uma venda.
2. O sistema gera um **PIX Copia e Cola** e **QR Code** via API Bancária.
3. O Worker agenda as notificações na fila do Redis.
4. No horário programado, o serviço de WhatsApp dispara a mensagem.
5. O sistema monitora o Webhook de pagamento.
6. Ao receber o pagamento, o status muda para `PAID` e envia um \"Obrigado\" automático.

---

## 7. Sistema de Régua de Cobrança

A régua será configurável por nível de severidade:
1.  **Lembrete Amigável (T-3)**: 3 dias antes do vencimento.
2.  **Dia do Vencimento (T-0)**: Envio do link de pagamento às 09:00.
3.  **Atraso Nível 1 (T+2)**: Notificação de esquecimento.
4.  **Atraso Nível 2 (T+7)**: Aviso de suspensão de serviço/negativação.

---

## 8. Integração WhatsApp (whatsapp-web.js)

### Arquitetura
Utilizaremos o `whatsapp-web.js` rodando em um container Linux com Chromium Headless.

- **Autenticação**: Via QR Code exibido no Dashboard do Admin.
- **Persistência**: `RemoteAuth` ou persistência de pasta `.wwebjs_auth` em volume Docker.
- **Múltiplos Usuários**: Cada Tenant terá seu próprio processo ou sessão isolada para evitar banimentos cruzados.
- **Boas Práticas**: 
    - Delay randômico entre mensagens (15-60 segundos).
    - Uso de variáveis dinâmicas (Nome do cliente, saudação) para evitar padrões repetitivos detectados pelo WhatsApp.

> [!CAUTION]
> O uso de bibliotecas não-oficiais acarreta risco de banimento se usado para spam. O sistema deve educar o usuário a usar apenas para cobranças legítimas.

---

## 9. Sistema PIX

Integração via API Pix (Banco Central):
- **Geração**: Requisição para o gateway (ex: Mercado Pago) enviando o valor e expiração.
- **Webhook**: Endpoint `/api/v1/payments/webhook` para atualização em tempo real.
- **Feedback**: Notificação push/email para o usuário quando o cliente paga.

---

## 10. Dashboard e UX/UI

### Design System
- **Estética**: Dark mode por padrão (estilo financeiro moderno), glassmorphism em cards.
- **KPIs**: 
    - Taxa de Inadimplência (%)
    - Total a Receber (Próximos 30 dias)
    - Recuperação de Crédito (Cobranças pagas após atraso)
- **Componentes**: Gráficos de linha (Recharts), tabelas interativas (TanStack Table).

---

## 11. Segurança

- **Auth**: JWT com Refresh Tokens e 2FA via App.
- **LGPD**: Criptografia de dados sensíveis de clientes (AES-256) em repouso.
- **Logs**: Auditoria completa de quem alterou o quê e quando.

---

## 12. Monetização (SaaS)

- **Free**: Até 5 cobranças/mês (limitado).
- **Starter**: R$ 49/mês (Até 50 cobranças, régua básica).
- **Pro**: R$ 99/mês (Cobranças ilimitadas, IA de Score, n8n integration).

---

## 13. Roadmap

- **Fase 1 (Mês 1)**: Core API, Docker Base, Auth, Cadastro de Clientes.
- **Fase 2 (Mês 2)**: Integração WA, Geração PIX, Régua de Cobrança.
- **Fase 3 (Mês 3)**: Dashboard avançado, Webhooks n8n, Beta testers.

---

## 14. Estrutura de Pastas

```text
/projeto-anti-calote
  /apps
    /web (Next.js)
    /api (NestJS)
    /wa-service (Node.js Worker)
  /packages
    /database (Prisma/TypeORM schemas)
    /shared (Interfaces, Utils)
  /infra
    /docker
    /nginx
  docker-compose.yml
```

---

## 15. APIs Necessárias

- **Mercado Pago API**: Pagamentos.
- **SendGrid**: Notificações por e-mail.
- **Twilio (Opcional)**: SMS de backup se o WA falhar.

---

## 16. Automações com n8n

O n8n será usado para fluxos complexos fora do core:
- Enviar relatório semanal por e-mail para o usuário.
- Integrar com Google Sheets para backup de inadimplentes.
- Disparar Webhooks para ferramentas de CRM externas.

---

## 17. Docker e Infraestrutura

### Docker Compose Preview
```yaml
services:
  db:
    image: postgres:15-alpine
    volumes: [postgres_data:/var/lib/postgresql/data]
  redis:
    image: redis:alpine
  api:
    build: ./apps/api
    depends_on: [db, redis]
  wa-worker:
    build: ./apps/wa-service
    environment: [PUPPETEER_EXECUTABLE_PATH=/usr/bin/chromium-browser]
```

---

## 18. Escalabilidade

- **Horizontal Scaling**: O worker de WA pode ser escalado via Kubernetes se houver milhares de sessões.
- **Caching**: Redis para evitar queries pesadas no Postgres em telas de dashboard.

---

## 19. Diferenciais Competitivos

- **Análise Preditiva**: \"Este cliente tem 80% de chance de pagar com 3 dias de atraso baseado no histórico\".
- **Widget de Cobrança**: Link rápido que o usuário pode colocar na bio do Instagram.
