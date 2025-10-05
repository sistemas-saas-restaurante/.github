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
-- Tabela de Produtos
CREATE TABLE products (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR NOT NULL,
  category VARCHAR NOT NULL,
  current_stock INTEGER NOT NULL,
  min_stock INTEGER NOT NULL,
  sale_price DECIMAL(10,2),
  created_at TIMESTAMP DEFAULT NOW()
);

-- Tabela de Movimentações
CREATE TABLE movements (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  product_id UUID REFERENCES products(id),
  type VARCHAR CHECK (type IN ('entrada', 'saida')),
  quantity INTEGER NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Tabela de Usuários
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  role VARCHAR NOT NULL,
  email VARCHAR UNIQUE NOT NULL,
  password_hash TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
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
| **Produção** | `https://gestaozesystem.com` | Sistema principal em uso |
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
