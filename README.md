# 📦 Container Flow - Sistema de Gestão de Containers

> Sistema completo para controle de entrada e saída de containers com rastreabilidade total de itens, automatização via IA e gestão eficiente de armazenagem.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Version](https://img.shields.io/badge/version-1.0.0-green.svg)
![Status](https://img.shields.io/badge/status-development-yellow.svg)

## 🎯 Visão Geral

Container Flow é uma plataforma SaaS desenvolvida para empresas de armazenagem e logística que precisam:

- ✅ Controlar entrada de containers via packing lists
- ✅ Rastrear itens individualmente dentro de cada container
- ✅ Gerenciar solicitações de retirada de clientes
- ✅ Manter acuracidade de estoque em tempo real
- ✅ Gerar relatórios e analytics automatizados

## 🚀 Funcionalidades Principais

### 🔄 Gestão de Entrada
- Upload e extração automática de packing lists em PDF via IA
- Cadastro manual com validação inteligente
- Geração automática de QR Codes
- Registro de fornecedores, clientes e produtos

### 📦 Controle de Containers
- Dashboard em tempo real com métricas
- Rastreabilidade completa item a item
- Gestão de localização física no armazém
- Histórico detalhado de movimentações

### 📤 Solicitações de Saída
- Criação de solicitações por clientes
- Workflow de aprovação
- Geração de ordens de separação
- Confirmação com assinatura digital
- Atualização automática de estoque

### 📊 Relatórios e Analytics
- Dashboard executivo com KPIs
- Relatórios de movimentação
- Análise de tempo de permanência
- Exportação para Excel/PDF

## 🛠️ Stack Tecnológica

### Frontend
- **React 18** + **TypeScript** - Interface moderna e type-safe
- **Tailwind CSS** - Estilização utilitária
- **Shadcn/ui** - Componentes de UI
- **React Hook Form** + **Zod** - Validação de formulários
- **TanStack Table** - Tabelas avançadas
- **Recharts** - Gráficos e visualizações

### Backend
- **Supabase** - Backend-as-a-Service
  - PostgreSQL para dados relacionais
  - Row Level Security (RLS)
  - Realtime subscriptions
  - Storage para arquivos
  - Auth integrado

### IA e Processamento
- **Claude API (Anthropic)** - Extração inteligente de packing lists
- **PDF.js** - Processamento de PDFs

### Deploy e Infraestrutura
- **Vercel** - Hospedagem do frontend
- **Supabase Cloud** - Backend gerenciado

## 📋 Pré-requisitos

- Node.js 18+ 
- npm ou pnpm
- Conta Supabase (gratuita)
- Conta Anthropic (Claude API)
- Conta Vercel (opcional)

## 🚀 Instalação e Setup

### 1. Clone o Repositório
```bash
git clone https://github.com/seu-usuario/container-flow.git
cd container-flow
```

### 2. Instale as Dependências
```bash
npm install
# ou
pnpm install
```

### 3. Configure as Variáveis de Ambiente

Crie um arquivo `.env.local`:
```env
# Supabase
NEXT_PUBLIC_SUPABASE_URL=sua_url_supabase
NEXT_PUBLIC_SUPABASE_ANON_KEY=sua_chave_publica
SUPABASE_SERVICE_ROLE_KEY=sua_chave_privada

# Claude API (Anthropic)
ANTHROPIC_API_KEY=sua_chave_anthropic

# App
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

### 4. Configure o Banco de Dados

Execute as migrations do Supabase:
```bash
# Conecte-se ao seu projeto Supabase
npx supabase link --project-ref seu-projeto-id

# Execute as migrations
npx supabase db push
```

Ou execute manualmente os scripts SQL em `supabase/migrations/`.

### 5. Inicie o Servidor de Desenvolvimento
```bash
npm run dev
```

Acesse: `http://localhost:3000`

## 📁 Estrutura do Projeto
```
container-flow/
├── src/
│   ├── app/                    # Next.js App Router
│   │   ├── (auth)/            # Rotas de autenticação
│   │   ├── (dashboard)/       # Rotas do dashboard
│   │   ├── api/               # API Routes
│   │   └── layout.tsx
│   ├── components/            # Componentes React
│   │   ├── ui/               # Componentes base (shadcn)
│   │   ├── containers/       # Componentes de containers
│   │   ├── requests/         # Componentes de solicitações
│   │   └── shared/           # Componentes compartilhados
│   ├── lib/                   # Utilitários e configurações
│   │   ├── supabase/         # Cliente Supabase
│   │   ├── anthropic/        # Cliente Claude
│   │   ├── validations/      # Schemas Zod
│   │   └── utils.ts          # Funções utilitárias
│   ├── hooks/                 # Custom React Hooks
│   ├── types/                 # TypeScript types
│   └── styles/               # Estilos globais
├── supabase/
│   ├── migrations/           # SQL migrations
│   ├── functions/            # Edge Functions
│   └── seed.sql             # Dados iniciais
├── public/                   # Arquivos estáticos
├── docs/                     # Documentação
│   ├── PRD.md               # Product Requirements
│   ├── API.md               # Documentação da API
│   └── DATABASE.md          # Modelo de dados
└── package.json
```

## 🔐 Autenticação e Permissões

O sistema possui 5 níveis de acesso:

- **Admin**: Acesso total ao sistema
- **Manager**: Gestão de containers e aprovação de solicitações
- **Operator**: Entrada de containers e processamento de saídas
- **Customer**: Visualização de containers próprios e criação de solicitações
- **Viewer**: Apenas consulta de dados

## 📊 Modelo de Dados

### Principais Entidades
```
organizations (1:N) users
organizations (1:N) warehouses (1:N) storage_locations
organizations (1:N) suppliers
organizations (1:N) customers
organizations (1:N) containers (1:N) container_items
containers (1:N) release_requests (1:N) release_request_items
containers (1:N) container_movements
```

Veja documentação completa em `docs/DATABASE.md`

## 🧪 Testes
```bash
# Testes unitários
npm run test

# Testes e2e
npm run test:e2e

# Coverage
npm run test:coverage
```

## 📦 Build e Deploy

### Build Local
```bash
npm run build
npm run start
```

### Deploy na Vercel
```bash
# Instale a CLI da Vercel
npm i -g vercel

# Deploy
vercel
```

Ou conecte seu repositório GitHub à Vercel para deploy automático.

## 🔄 Fluxo de Trabalho

### 1. Entrada de Container
```
Upload PDF → Extração via IA → Revisão → Confirmação → 
QR Code Gerado → Notificação Cliente
```

### 2. Solicitação de Retirada
```
Cliente Seleciona Itens → Cria Solicitação → Gestor Aprova → 
Ordem de Separação → Operador Confirma Saída → Estoque Atualizado
```

## 🤝 Contribuindo

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📝 Roadmap

- [x] MVP - Entrada de containers
- [x] Solicitações e saídas
- [ ] Dashboard analítico
- [ ] App mobile (PWA)
- [ ] Integração com ERPs
- [ ] Integração WhatsApp
- [ ] API pública
- [ ] Inventário físico

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

## 👥 Time

Desenvolvido por **Vectra Cargo** - Navegantes/SC, Brasil

## 📞 Suporte

- 📧 Email: suporte@vectra.com.br
- 📱 WhatsApp: +55 (47) 99999-9999
- 🌐 Website: https://vectra.com.br

## 🙏 Agradecimentos

- [Anthropic](https://www.anthropic.com) - Claude API
- [Supabase](https://supabase.com) - Backend-as-a-Service
- [Vercel](https://vercel.com) - Hospedagem
- [Shadcn/ui](https://ui.shadcn.com) - Componentes de UI

---

⭐ Se este projeto foi útil para você, considere dar uma estrela!
