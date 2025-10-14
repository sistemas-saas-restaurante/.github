<div align="center">

# 🏢 GestaoZe System – Plataforma Integrada de Gestão Empresarial

<img width="700" height="700" alt="gestao de estoque" src="https://github.com/user-attachments/assets/5ea68abf-e440-48c3-a250-6a5a5b45b1b2" />

[![Android](https://img.shields.io/badge/Android%20App-React%20Native%20%2B%20Expo-61DAFB)](https://github.com/gestaozesystem/app)
[![Web](https://img.shields.io/badge/Sistema%20Empresarial-Next.js%20%2B%20Supabase-blue)](https://github.com/gestaozesystem/web)
[![Banco de Dados](https://img.shields.io/badge/Database-Supabase%20(PostgreSQL)-green)](https://supabase.com)
[![License](https://img.shields.io/badge/license-MIT-brightgreen)](LICENSE)
[![Status](https://img.shields.io/badge/status-Ativo-success)](https://github.com/gestaozesystem)

**Plataforma unificada para controle de estoque, vendas, análises e automação empresarial**

</div>

---

## 📋 Índice

- [Visão Geral](#visão-geral)
- [Arquitetura do Ecossistema](#arquitetura-do-ecossistema)
- [Repositórios Oficiais](#repositórios-oficiais)
- [Banco de Dados Compartilhado (Supabase)](#banco-de-dados-compartilhado-supabase)
- [Integração entre os Sistemas](#integração-entre-os-sistemas)
- [Fluxo de Dados](#fluxo-de-dados)
- [Tecnologias Utilizadas](#tecnologias-utilizadas)
- [Ambientes e Deploy](#ambientes-e-deploy)
- [Padronização de Código e Contribuição](#padronização-de-código-e-contribuição)
- [Roadmap de Evolução](#roadmap-de-evolução)
- [Licença e Contato](#licença-e-contato)

---

## 🚀 Visão Geral

O **GestaoZe System** é uma organização que mantém dois sistemas interconectados voltados à **gestão de estoque, vendas, relatórios e análise inteligente de dados**.

- 📱 **App Mobile**: voltado para operações diárias e controle de estoque em tempo real.  
- 🖥️ **Sistema Empresarial Web**: destinado à gestão estratégica, relatórios financeiros, cadastros e administração geral.  

Ambos compartilham o mesmo **banco de dados Supabase**, o que garante sincronização automática e consistência de dados em tempo real.

---

## 🧩 Arquitetura do Ecossistema

A plataforma é composta por três camadas principais:

```mermaid
graph TD
    A[GestaoZe App (Mobile)] -->|API REST| B[(Supabase - PostgreSQL)]
    C[GestaoZe Web (Sistema Empresarial)] -->|API REST / RPC| B
    B --> D[Análises com IA e Dashboards]
```

### Camadas

- **Frontend Mobile (React Native + Expo)**  
  Interface mobile moderna e responsiva com suporte offline e integração nativa a notificações.

- **Frontend Web (Next.js ou React)**  
  Painel administrativo avançado para gestão de múltiplas áreas do negócio.

- **Backend (Supabase)**  
  API segura, autenticação JWT, triggers SQL e storage integrado.

- **IA e Analytics**  
  Módulos integrados com o Supabase para análises preditivas, métricas e relatórios dinâmicos.

---

## 📁 Repositórios Oficiais

| Repositório | Descrição | Stack |
|--------------|------------|--------|
| [📱 `app`](https://github.com/gestaozesystem/app) | Aplicativo Android/iOS para controle operacional de estoque e vendas | React Native + Expo + Supabase |
| [💼 `web`](https://github.com/gestaozesystem/web) | Sistema empresarial para gestão, relatórios e administração central | Next.js / React + Supabase |
| [🗄️ `database`](https://github.com/gestaozesystem/database) *(opcional)* | Scripts SQL, schemas e seeds do banco compartilhado | PostgreSQL (Supabase) |

> Ambos os sistemas utilizam **autenticação centralizada, triggers e policies do Supabase**.

---

## 🗄️ Banco de Dados Compartilhado (Supabase)

O banco de dados é **único** para todos os ambientes, hospedado no **Supabase**, utilizando **PostgreSQL** como base principal.

### Estrutura Central

```sql
-- WARNING: This schema is for context only and is not meant to be run.
-- Table order and constraints may not be valid for execution.

CREATE TABLE public.admin_users (
  id uuid NOT NULL DEFAULT gen_random_uuid(),
  email character varying NOT NULL UNIQUE,
  username character varying UNIQUE,
  password_hash character varying NOT NULL,
  senha character varying,
  name character varying,
  nome character varying,
  role character varying DEFAULT 'admin'::character varying,
  cargo character varying,
  is_active boolean DEFAULT true,
  ativo boolean DEFAULT true,
  last_login timestamp with time zone,
  ultimo_acesso timestamp with time zone,
  created_at timestamp with time zone DEFAULT now(),
  updated_at timestamp with time zone DEFAULT now(),
  CONSTRAINT admin_users_pkey PRIMARY KEY (id)
);
CREATE TABLE public.categorias (
  id uuid NOT NULL DEFAULT gen_random_uuid(),
  nome character varying NOT NULL UNIQUE,
  icone character varying DEFAULT '📦'::character varying,
  ativo boolean DEFAULT true,
  created_at timestamp with time zone DEFAULT now(),
  updated_at timestamp with time zone DEFAULT now(),
  CONSTRAINT categorias_pkey PRIMARY KEY (id)
);
CREATE TABLE public.logs (
  id uuid NOT NULL DEFAULT gen_random_uuid(),
  user_id uuid,
  action character varying NOT NULL,
  entity_type character varying,
  entity_id uuid,
  description text,
  ip_address inet,
  user_agent text,
  metadata jsonb,
  created_at timestamp with time zone DEFAULT now(),
  CONSTRAINT logs_pkey PRIMARY KEY (id),
  CONSTRAINT logs_user_id_fkey FOREIGN KEY (user_id) REFERENCES public.admin_users(id)
);
CREATE TABLE public.menu_diario (
  id uuid NOT NULL DEFAULT gen_random_uuid(),
  planejamento_semanal_id uuid NOT NULL,
  menu_item_id uuid NOT NULL,
  data_planejada date NOT NULL,
  periodo_refeicao character varying NOT NULL DEFAULT 'almoco'::character varying CHECK (periodo_refeicao::text = ANY (ARRAY['cafe_manha'::character varying::text, 'almoco'::character varying::text, 'jantar'::character varying::text])),
  quantidade_estimada integer NOT NULL DEFAULT 1,
  receita_estimada numeric DEFAULT 0,
  status character varying DEFAULT 'planejado'::character varying CHECK (status::text = ANY (ARRAY['planejado'::character varying::text, 'preparando'::character varying::text, 'pronto'::character varying::text, 'cancelado'::character varying::text])),
  observacoes text,
  created_at timestamp with time zone DEFAULT now(),
  CONSTRAINT menu_diario_pkey PRIMARY KEY (id),
  CONSTRAINT menu_diario_planejamento_semanal_id_fkey FOREIGN KEY (planejamento_semanal_id) REFERENCES public.planejamento_semanal(id),
  CONSTRAINT menu_diario_menu_item_id_fkey FOREIGN KEY (menu_item_id) REFERENCES public.menu_items(id)
);
CREATE TABLE public.menu_item_ingredientes (
  id uuid NOT NULL DEFAULT gen_random_uuid(),
  menu_item_id uuid NOT NULL,
  produto_id uuid NOT NULL,
  quantidade numeric NOT NULL CHECK (quantidade > 0::numeric),
  unidade character varying NOT NULL DEFAULT 'unidade'::character varying,
  opcional boolean DEFAULT false,
  observacoes text,
  created_at timestamp with time zone DEFAULT now(),
  CONSTRAINT menu_item_ingredientes_pkey PRIMARY KEY (id),
  CONSTRAINT menu_item_ingredientes_menu_item_id_fkey FOREIGN KEY (menu_item_id) REFERENCES public.menu_items(id),
  CONSTRAINT menu_item_ingredientes_produto_id_fkey FOREIGN KEY (produto_id) REFERENCES public.produtos(id)
);
CREATE TABLE public.menu_items (
  id uuid NOT NULL DEFAULT gen_random_uuid(),
  nome character varying NOT NULL,
  descricao text,
  categoria_id uuid,
  preco_venda numeric NOT NULL,
  custo_ingredientes numeric NOT NULL DEFAULT 0,
  tempo_preparo integer NOT NULL DEFAULT 0,
  dificuldade character varying DEFAULT 'medium'::character varying CHECK (dificuldade::text = ANY (ARRAY['easy'::character varying::text, 'medium'::character varying::text, 'hard'::character varying::text])),
  porcoes integer DEFAULT 1,
  score_popularidade integer DEFAULT 0 CHECK (score_popularidade >= 0 AND score_popularidade <= 100),
  disponivel boolean DEFAULT true,
  destaque boolean DEFAULT false,
  calorias integer,
  proteina_g numeric,
  carboidratos_g numeric,
  gordura_g numeric,
  tags ARRAY,
  criado_por uuid,
  ativo boolean DEFAULT true,
  created_at timestamp with time zone DEFAULT now(),
  updated_at timestamp with time zone DEFAULT now(),
  CONSTRAINT menu_items_pkey PRIMARY KEY (id),
  CONSTRAINT menu_items_categoria_id_fkey FOREIGN KEY (categoria_id) REFERENCES public.categorias(id),
  CONSTRAINT menu_items_criado_por_fkey FOREIGN KEY (criado_por) REFERENCES public.admin_users(id)
);
CREATE TABLE public.movements (
  id uuid NOT NULL DEFAULT gen_random_uuid(),
  product_id uuid NOT NULL,
  type character varying NOT NULL,
  quantity integer NOT NULL,
  previous_stock integer,
  new_stock integer,
  unit_cost numeric,
  total_cost numeric,
  notes text,
  supplier character varying,
  invoice_number character varying,
  created_by uuid,
  created_at timestamp with time zone DEFAULT now(),
  CONSTRAINT movements_pkey PRIMARY KEY (id),
  CONSTRAINT movements_product_id_fkey FOREIGN KEY (product_id) REFERENCES public.produtos(id),
  CONSTRAINT movements_created_by_fkey FOREIGN KEY (created_by) REFERENCES public.admin_users(id)
);
CREATE TABLE public.planejamento_semanal (
  id uuid NOT NULL DEFAULT gen_random_uuid(),
  data_inicio date NOT NULL,
  data_fim date NOT NULL,
  status character varying DEFAULT 'ativo'::character varying CHECK (status::text = ANY (ARRAY['rascunho'::character varying::text, 'planejado'::character varying::text, 'ativo'::character varying::text, 'concluido'::character varying::text])),
  observacoes text,
  receita_estimada numeric DEFAULT 0,
  criado_por uuid,
  created_at timestamp with time zone DEFAULT now(),
  updated_at timestamp with time zone DEFAULT now(),
  CONSTRAINT planejamento_semanal_pkey PRIMARY KEY (id),
  CONSTRAINT planejamento_semanal_criado_por_fkey FOREIGN KEY (criado_por) REFERENCES public.admin_users(id)
);
CREATE TABLE public.produtos (
  id uuid NOT NULL DEFAULT gen_random_uuid(),
  nome character varying NOT NULL,
  categoria_id uuid,
  preco numeric NOT NULL DEFAULT 0,
  custo numeric DEFAULT 0,
  current_stock integer DEFAULT 0,
  estoque_atual integer DEFAULT 0,
  min_stock integer DEFAULT 0,
  estoque_minimo integer DEFAULT 0,
  max_stock integer,
  unidade character varying DEFAULT 'unidade'::character varying,
  descricao text,
  codigo_barras character varying,
  ativo boolean DEFAULT true,
  created_by uuid,
  created_at timestamp with time zone DEFAULT now(),
  updated_at timestamp with time zone DEFAULT now(),
  CONSTRAINT produtos_pkey PRIMARY KEY (id),
  CONSTRAINT produtos_categoria_id_fkey FOREIGN KEY (categoria_id) REFERENCES public.categorias(id),
  CONSTRAINT produtos_created_by_fkey FOREIGN KEY (created_by) REFERENCES public.admin_users(id)
);
CREATE TABLE public.reports (
  id uuid NOT NULL DEFAULT gen_random_uuid(),
  title character varying NOT NULL,
  type character varying,
  filters jsonb,
  data jsonb,
  generated_by uuid,
  created_at timestamp with time zone DEFAULT now(),
  CONSTRAINT reports_pkey PRIMARY KEY (id),
  CONSTRAINT reports_generated_by_fkey FOREIGN KEY (generated_by) REFERENCES public.admin_users(id)
);
CREATE TABLE public.suppliers (
  id uuid NOT NULL DEFAULT uuid_generate_v4(),
  name character varying NOT NULL,
  contact character varying,
  phone character varying,
  email character varying,
  address text,
  category character varying,
  status character varying DEFAULT 'active'::character varying CHECK (status::text = ANY (ARRAY['active'::character varying, 'inactive'::character varying]::text[])),
  last_order timestamp with time zone,
  products_count integer DEFAULT 0,
  created_at timestamp with time zone DEFAULT timezone('utc'::text, now()),
  updated_at timestamp with time zone DEFAULT timezone('utc'::text, now()),
  CONSTRAINT suppliers_pkey PRIMARY KEY (id)
);
```

### Características Técnicas

- 🔐 Autenticação e autorização via **Supabase Auth**
- 🪄 Funções e políticas de segurança (Row Level Security)
- 🌐 WebSocket para **sincronização em tempo real**
- 🧠 Funções RPC para IA e relatórios dinâmicos

---

## 🔗 Integração entre os Sistemas

A comunicação entre o app mobile e o sistema web ocorre **diretamente via Supabase API** e **módulos REST**.  
Ambos compartilham:
- Estrutura de tabelas e schemas
- Autenticação centralizada
- Logs e auditorias
- Políticas de acesso por roles

### Perfis de Usuário

| Perfil | Acesso no App | Acesso no Sistema Web |
|--------|----------------|-----------------------|
| **Administrador** | Total | Total |
| **Gerente** | Operações e relatórios | Estratégico e financeiro |
| **Estoque** | Movimentações e produtos | Consulta de dados |

---

## 🔄 Fluxo de Dados

```mermaid
sequenceDiagram
  participant U as Usuário
  participant A as App Mobile
  participant W as Sistema Web
  participant S as Supabase DB

  U->>A: Realiza login
  A->>S: Autentica via Supabase Auth
  U->>A: Adiciona produto
  A->>S: POST /products
  W->>S: Consulta novos produtos
  S-->>W: Retorna dados sincronizados
  W->>A: Atualizações via realtime
```

O **Supabase Realtime** garante que alterações feitas em um sistema sejam imediatamente refletidas no outro.

---

## 🧠 Tecnologias Utilizadas

| Camada | Tecnologias |
|--------|--------------|
| **Mobile App** | React Native, Expo, React Navigation, AsyncStorage |
| **Web System** | Next.js / React, TailwindCSS, Axios, Chart.js |
| **Backend** | Supabase (PostgreSQL + Auth + Functions) |
| **Infraestrutura** | Vercel (Web), Expo Cloud (App), Supabase Hosting |
| **IA e Analytics** | Modelos integrados no Supabase Functions |
| **CI/CD** | GitHub Actions |

---

## 🌎 Ambientes e Deploy

| Ambiente | URL | Descrição |
|-----------|-----|-----------|
| **Produção** | `https://gestao.restpedacinhodoceu.com.br` | Sistema principal em uso |
| **Mobile** | `https://expo.dev/@gestaoze/app` | App distribuído via Expo |
| **Supabase Project** | `https://app.supabase.io/project/gestaoze` | Banco de dados e autenticação |

### Variáveis de Ambiente (Padronização)

```env
SUPABASE_URL=https://xxxxx.supabase.co
SUPABASE_ANON_KEY=xxxxx
API_BASE_URL=https://api.gestaozesystem.com
ENVIRONMENT=production
```

---

## 🧱 Padronização de Código e Contribuição

- Commits seguem o padrão **Conventional Commits**
- Code style padronizado com **ESLint + Prettier**
- Pull requests revisados via **GitHub Actions**
- Estrutura modular: cada repositório possui seu próprio `README.md`, testes e configuração de CI

### Contribuindo

1. Faça fork do repositório desejado (`app` ou `web`)  
2. Crie uma branch:  
   ```bash
   git checkout -b feature/minha-funcionalidade
   ```
3. Envie suas alterações:
   ```bash
   git push origin feature/minha-funcionalidade
   ```
4. Abra um Pull Request

---

## 🛣️ Roadmap de Evolução

| Versão | Novidades Planejadas |
|---------|----------------------|
| **1.1.0** | Integração com NFe, módulo financeiro e automação de compras |
| **1.2.0** | Dashboard do vendedor, módulo multi-empresa |
| **2.0.0** | IA avançada, integração com ERPs e marketplace interno |

---

## 📜 Licença e Contato

Este projeto é licenciado sob a [Licença MIT](LICENSE).  

### 📞 Contato

**GestaoZe System**  
📧 [suporte@gestaozesystem.com](mailto:suporte@gestaozesystem.com)  
🌐 [gestaozesystem.com](https://gestaozesystem.com)  
📱 [WhatsApp](https://wa.me/5511999999999)  

---

<div align="center">
  <small>© 2025 GestaoZe System — Plataforma integrada para controle e inteligência empresarial</small>
</div>
