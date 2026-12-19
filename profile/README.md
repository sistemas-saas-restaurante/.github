<div align="center">

<img src="https://avatars.githubusercontent.com/u/231358661?v=4&s=208" alt="Sistemas Restaurante Pedacinho do Céu" width="104" />

# Sistemas Restaurante Pedacinho do Céu

**Os sistemas que nasceram dentro de um restaurante de verdade.** Site, BI, controle financeiro, gorjeta dos garçons, consumo da equipe e apps de relatório, todos feitos para o bar e restaurante Pedacinho do Céu, no sul da Ilha de Florianópolis. Foi daqui que saiu o Tempero PDV.

[![Evolução](https://img.shields.io/badge/Evolu%C3%A7%C3%A3o-Tempero_PDV-142220?style=for-the-badge)](https://github.com/Tempero-PDV)
[![Equipe](https://img.shields.io/badge/Equipe-funcionarios.restpedacinhodoceu-4f7872?style=for-the-badge)](https://funcionarios.restpedacinhodoceu.com.br)
[![BI](https://img.shields.io/badge/BI-Streamlit_ao_vivo-FF4B4B?style=for-the-badge)](https://bigdataestacio.streamlit.app)
[![Extensão](https://img.shields.io/badge/Extens%C3%A3o-Est%C3%A1cio_Florian%C3%B3polis-0B3D91?style=for-the-badge)](https://github.com/Sistemas-de-Informacao-Estacio)

[A história](#a-história) · [O que os sistemas fazem](#o-que-os-sistemas-fazem) · [Em números](#em-números) · [Arquitetura](#arquitetura) · [Stack](#stack) · [Repositórios](#repositórios) · [Como trabalhamos](#como-trabalhamos)

</div>

---

### A história

Tudo começou como projeto de extensão do curso de Sistemas de Informação da Estácio: entender as vendas do
restaurante a partir dos relatórios do PDV. A análise virou painel, o painel virou sistema, e cada dor do salão, da
cozinha e do caixa ganhou uma ferramenta própria. Quando as ferramentas ficaram grandes demais para viver separadas,
elas se juntaram num produto só: o [**Tempero PDV**](https://github.com/Tempero-PDV), que hoje roda no Pedacinho do Céu
todos os dias.

```mermaid
timeline
  title Do relatório em PDF ao PDV
  Extensão universitária : análise das vendas em Python : painel no Streamlit
  Ferramentas da casa : gorjeta dos garçons : consumo da equipe : controle de gastos
  Gestão : BI com as planilhas do PDV : apps financeiros : site e cardápio
  Produto : Tempero PDV
```

### O que os sistemas fazem

| Salão e equipe | Financeiro e dados | Presença |
|---|---|---|
| Divisão da gorjeta (os 10%) entre os garçons por turno | Painel de receitas com tendências, comparativos e previsão de vendas | Site oficial com cardápio, ambiente, localização e chatbot |
| Consumo dos funcionários com desconto e controle de produtos | BI que consolida as planilhas de consumo e vendas do PDV | Galeria de fotos dos pratos e cardápio em JSON |
| Meu Salário: o funcionário vê ganhos, dias trabalhados e pagamentos | Automação que lê os relatórios de venda em PDF e gera planilhas Excel | Blog com receitas, novidades e eventos |
| Gestão de equipe, salários e RH | Controle de gastos por categoria e fornecedor | Apresentação do relatório de extensão |

### Em números

| | |
|---|---|
| **20** repositórios | **1** restaurante real como laboratório, desde o primeiro relatório |
| **2** apps Android (vendas e financeiro) | **4** linguagens: TypeScript, Python, JavaScript e HTML |
| **3** frameworks de painel: React, Angular e Streamlit | **1** produto que nasceu daqui: Tempero PDV |

### Arquitetura

```mermaid
flowchart LR
  PDV["PDV do restaurante<br/>relatórios em PDF e planilhas"] --> ETL["Extração<br/>Python"]
  ETL --> XLS["Planilhas Excel"]
  ETL --> BI[("Base consolidada")]
  BI --> P1["Painéis web<br/>React e Angular"]
  BI --> P2["Streamlit"]
  BI --> APP["Apps Android<br/>Expo"]
  G["Garçons e equipe"] --> GZ["Gorjeta, salário<br/>e consumo"]
  C["Clientes"] --> SITE["Site, cardápio e blog"]
```

### Stack

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white)
![Expo](https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

### Repositórios

#### Gestão e operação

| Repositório | O que tem | Acesso |
|---|---|---|
| [painel-pedacinho-do-ceu-saas](https://github.com/sistemas-saas-restaurante/painel-pedacinho-do-ceu-saas) | Beach Byte Balance: SaaS de gestão interna para restaurantes, com controle de consumo de funcionários, produtos, pagamentos, relatórios e dashboards analíticos. | privado |
| [painel-restaurante-angular](https://github.com/sistemas-saas-restaurante/painel-restaurante-angular) | RestaurantFlow: plataforma de gestão de restaurantes em Angular com análise de dados em tempo real, IA, pedidos, cardápio, estoque e relatórios. | privado |
| [sistema-empresarial-saas](https://github.com/sistemas-saas-restaurante/sistema-empresarial-saas) | Sistema de gestão empresarial SaaS: processa planilhas automaticamente, mostra dados em visualizações interativas, gerencia leads e projetos e inclui site institucional completo. | privado |
| [controle-gastos](https://github.com/sistemas-saas-restaurante/controle-gastos) | Controle de gastos do restaurante: registro de despesas por categoria, fornecedores, relatórios e gráficos, em React, Vite, TypeScript, Tailwind CSS, shadcn/ui e Supabase. | privado · [site](https://outtake-guide.lovable.app) |
| [garcons](https://github.com/sistemas-saas-restaurante/garcons) | Sistema web para dividir a gorjeta (os 10%) entre os garçons: cadastro de funcionários, turnos, registro de valores e cálculo automático da distribuição por diferentes critérios. | privado |
| [salario-funcionario-web](https://github.com/sistemas-saas-restaurante/salario-funcionario-web) | Versão web do Meu Salário: o funcionário acompanha ganhos, dias trabalhados e pagamentos, com React, Vite, Tailwind CSS e Supabase. | privado |
| [api-restaurant](https://github.com/sistemas-saas-restaurante/api-restaurant) | API REST de restaurante online em Flask, Flask-RESTful, SQLAlchemy e Marshmallow: cardápio, pedidos, clientes e migrações de banco, com documentação da stack. | privado |

#### Dados e BI

| Repositório | O que tem | Acesso |
|---|---|---|
| [BI-restaurante-pedacinho-do-ceu](https://github.com/sistemas-saas-restaurante/BI-restaurante-pedacinho-do-ceu) | BI do restaurante Pedacinho do Céu: extrai dados das planilhas de consumo e vendas do PDV, monta a base consolidada em Python e mostra tudo num dashboard web em TypeScript. | privado |
| [dados-pedacinhodoceu](https://github.com/sistemas-saas-restaurante/dados-pedacinhodoceu) | Sistema de visualização e análise financeira do restaurante Pedacinho do Céu: monitoramento de receitas, tendências e planejamento financeiro com Python e páginas web na Vercel. | privado |
| [pedacinho-website](https://github.com/sistemas-saas-restaurante/pedacinho-website) | Dashboard financeiro do Pedacinho do Céu: análise das receitas do restaurante com React 18, Webpack 5 e insights automáticos gerados pelo Google Gemini 2.0 Flash. | privado |
| [pedacinho-do-ceu-app-web-financeiro](https://github.com/sistemas-saas-restaurante/pedacinho-do-ceu-app-web-financeiro) | Plataforma web de análise, visualização e previsão das vendas do restaurante Pedacinho do Céu, em React e TypeScript integrada ao Supabase em tempo real. | privado |
| [relatorio-vendas-pedacinho-do-ceu](https://github.com/sistemas-saas-restaurante/relatorio-vendas-pedacinho-do-ceu) | Fork do sistema de análise de vendas do Pedacinho do Céu: transforma relatórios do PDV em dashboards e indicadores, com extração em Python, Supabase, versão web e instalador Windows. | privado · fork de [estevam5s/relatorio-vendas-pedacinho-do-ceu](https://github.com/estevam5s/relatorio-vendas-pedacinho-do-ceu) |
| [relatorio-garcon](https://github.com/sistemas-saas-restaurante/relatorio-garcon) | Automação que extrai dados dos relatórios de vendas em PDF e gera planilhas Excel com o valor total dos acréscimos (salário dos garçons) separado por dia, em Python com página web. | privado |
| [bigdataestacio.streamlit.app](https://github.com/sistemas-saas-restaurante/bigdataestacio.streamlit.app) | Análise de dados de um bar e restaurante no sul da Ilha de Florianópolis, publicada no Streamlit Cloud: vendas, produtos, clientes e insights para decisões estratégicas, em Python com Pandas e Plotly. | público · [app](https://bigdataestacio.streamlit.app) |

#### Apps mobile

| Repositório | O que tem | Acesso |
|---|---|---|
| [apk-relatorio-vendas](https://github.com/sistemas-saas-restaurante/apk-relatorio-vendas) | App Android em Expo para consultar os relatórios de vendas do restaurante no celular: indicadores, gráficos, navegação por abas e gaveta, dados no Supabase e build de APK pelo EAS. | privado |
| [app-mobile-financeiro-pedacinho-do-ceu](https://github.com/sistemas-saas-restaurante/app-mobile-financeiro-pedacinho-do-ceu) | App mobile financeiro do Pedacinho do Céu em React Native, Expo e TypeScript: receitas, despesas, gráficos e acompanhamento do caixa do restaurante no celular. | privado |

#### Site, cardápio e conteúdo

| Repositório | O que tem | Acesso |
|---|---|---|
| [restpedacinhodoceu.com.br](https://github.com/sistemas-saas-restaurante/restpedacinhodoceu.com.br) | Site oficial do restaurante Pedacinho do Céu (restpedacinhodoceu.com.br): cardápio, ambiente, localização, contato e chatbot com IA (Dify), responsivo em HTML, CSS e JavaScript, com Docker. | privado |
| [galeria-imagens-restaurante](https://github.com/sistemas-saas-restaurante/galeria-imagens-restaurante) | Galeria de imagens e cardápio do restaurante Pedacinho do Céu: fotos dos pratos e do ambiente, cardápio em JSON e layout responsivo em Next.js, Tailwind CSS e shadcn/ui. | privado |
| [blog-pedacinho-do-ceu](https://github.com/sistemas-saas-restaurante/blog-pedacinho-do-ceu) | Blog do restaurante Pedacinho do Céu: receitas, novidades, eventos e histórias da casa, com páginas estáticas, servidor Node.js, SEO e robots.txt, publicado na Vercel. | privado |
| [apresentacao-relatorio](https://github.com/sistemas-saas-restaurante/apresentacao-relatorio) | Apresentação do relatório do projeto de extensão com o restaurante Pedacinho do Céu: roteiro de extensão, problemas encontrados, soluções desenvolvidas e resultados, em página HTML. | privado |

### Como trabalhamos

- **O salão manda.** Cada sistema começou com uma dor concreta de quem trabalha no restaurante, não com uma ideia de produto.
- **Dados reais, protegidos.** Valores de venda e salários nunca vão para repositório público; os painéis leem da base, não do código.
- **O que deu certo vira produto.** As ferramentas que provaram valor aqui foram reescritas e unificadas no
  [Tempero PDV](https://github.com/Tempero-PDV).

### Contato

[Tempero PDV](https://github.com/Tempero-PDV) · [estevamsouza.com.br](https://estevamsouza.com.br) · [GitHub @estevam5s](https://github.com/estevam5s) · [contato@estevamsouza.com.br](mailto:contato@estevamsouza.com.br)

<sub>© Estevam Souza · Sistemas Restaurante Pedacinho do Céu</sub>
