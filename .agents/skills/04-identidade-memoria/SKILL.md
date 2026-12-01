
---
name: 04-identidade-memoria
description: Define o padrão visual mobile-first, a stack tecnológica de custo zero e a memória de decisões técnicas do projeto.
---

# Padrão Tecnológico (Custo Zero)
- **Tipo de App:** PWA (Progressive Web App) Mobile-First (instalável na tela inicial do celular e responsivo no desktop).
- **Frontend:** React + Vite + TypeScript + Tailwind CSS + ícones Lucide React.
- **Banco de Dados:** Dexie.js (IndexedDB local offline no aparelho) ou Supabase (PostgreSQL gratuito na nuvem), conforme definido na arquitetura.

# Identidade Visual e Usabilidade (Celular)
- **Uso com uma mão:** Botões principais e ações frequentes devem ter altura mínima de 44px e fácil alcance.
- **Semáforo de Alertas:** Usar cores claras e consistentes para prazos e status:
  - Verde: Em dia / Pago.
  - Amarelo: Atenção / Próximo do vencimento.
  - Vermelho: Urgente / Vencido.
- **Layout:** Cards limpos, fonte legível, formulários objetivos e sem tabelas largas que quebrem a tela do celular.
- **Formatação:** Moeda em Real (`R$ 0,00`) e datas no padrão brasileiro (`DD/MM/AAAA`).

# Memória de Decisões do Projeto
*(Registre aqui escolhas específicas tomadas durante o projeto)*
- Offline-first priorizado para uso rápido em campo.
