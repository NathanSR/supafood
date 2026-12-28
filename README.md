# SupaFood

Sistema web para **gestão de restaurantes**, desenvolvido com **Next.js 16**, **Supabase** e componentes modernos de interface, explorando também integrações e fluxos com **Inteligência Artificial**.

**[Acesse a demonstração ao vivo](https://supafood.vercel.app)**

> ![Screenshot do SupaFood](COLOQUE_AQUI_O_LINK_OU_CAMINHO_DO_PRINT.png)
> *(Adicione 1–2 prints ou um GIF curto mostrando o painel, cardápio ou fluxo de pedidos.)*

---

## Sobre o Projeto

O **SupaFood** foi criado com o objetivo de construir uma aplicação completa de gestão para restaurantes combinando arquitetura moderna em **Next.js**, banco de dados relacional com **Supabase**, validação robusta de dados com **Zod**, visualização de indicadores com **Recharts** e boas práticas de UI/UX.

## Funcionalidades

- Gestão de fluxos de restaurante integrada ao **Supabase** (PostgreSQL / SQL)
- Interface moderna e acessível com **Shadcn UI / Radix UI**
- Gráficos e métricas visuais com **Recharts**
- Validação de formulários e schemas com **Zod**
- Suporte a internacionalização (i18n) com **next-intl**
- Integrações e experimentações com **Inteligência Artificial** (MCPs / automações)
- Deploy contínuo na **Vercel**

*(Sinta-se à vontade para listar os módulos exatos, ex.: cardápio, pedidos, mesas, dashboard.)*

## Tecnologias Utilizadas

- **Framework:** [Next.js 16](https://nextjs.org/) & [React 19](https://react.dev/)
- **Linguagem:** TypeScript
- **Banco de Dados & Backend:** [Supabase](https://supabase.com/) (SQL / PostgreSQL)
- **UI & Componentes:** Shadcn UI & Radix UI
- **Gráficos:** [Recharts](https://recharts.org/)
- **Validação:** [Zod](https://zod.dev/)
- **Internacionalização:** [next-intl](https://next-intl.dev/)
- **Hospedagem:** [Vercel](https://vercel.com/)

## Como Rodar Localmente

### Pré-requisitos
- Node.js (v18+ recomendado)
- Conta/projeto configurado no Supabase

### Passo a passo

```bash
# 1. Clone o repositório
git clone https://github.com/NathanSR/supafood.git
cd supafood

# 2. Instale as dependências
npm install

# 3. Configure as variáveis de ambiente
cp .env.example .env.local
# Preencha as variáveis indicadas no .env.example

# 4. Inicie o servidor de desenvolvimento
npm run dev
```

Acesse `http://localhost:3000` no navegador.

### Scripts Disponíveis

| Comando | Descrição |
|---|---|
| `npm run dev` | Inicia o servidor em modo de desenvolvimento |
| `npm run build` | Gera a build de produção |
| `npm run start` | Inicia a aplicação em modo de produção |
| `npm run lint` | Executa a verificação de código (lint) |

## Próximos Passos / Melhorias Planejadas

- [ ] Adicionar testes automatizados (unitários e/ou E2E)
- [ ] Configurar pipeline de CI no GitHub Actions (`lint` + `build` + `test`)
- [ ] Documentar schema do banco e fluxos principais com diagramas

## Autor

Desenvolvido por **Nathan** — [GitHub](https://github.com/NathanSR) · [LinkedIn](# GymAux

Aplicação web moderna para **gerenciamento de treinos de academia**, construída com foco em performance, experiência mobile-first e funcionamento offline (PWA) com sincronização de dados.

**[Acesse a demonstração ao vivo](https://gymaux.vercel.app)**

> ![Screenshot do GymAux](COLOQUE_AQUI_O_LINK_OU_CAMINHO_DO_PRINT.png)
> *(Adicione 1–2 prints ou um GIF curto mostrando o fluxo principal do app.)*

---

## Sobre o Projeto

O **GymAux** nasceu para resolver a necessidade de acompanhar treinos de forma rápida, intuitiva e confiável mesmo em ambientes com internet instável (como academias). Combinando **Next.js 16**, **Supabase** e armazenamento local com **Dexie**, o app prioriza velocidade de uso e persistência offline.

## Funcionalidades

- Gerenciamento e acompanhamento de treinos
- Suporte **PWA / offline-first** com persistência local via **Dexie**
- Interface responsiva e animações fluidas com **Framer Motion**
- Suporte a internacionalização (i18n) com **next-intl**
- Integração com **Supabase** (autenticação / banco de dados PostgreSQL)
- Deploy contínuo na **Vercel**

*(Ajuste ou detalhe as telas específicas do app conforme desejar.)*

## Tecnologias Utilizadas

- **Framework:** [Next.js 16](https://nextjs.org/) (App Router) & [React 19](https://react.dev/)
- **Linguagem:** TypeScript
- **Banco de Dados & Backend:** [Supabase](https://supabase.com/) (PostgreSQL / SQL)
- **Offline Storage / PWA:** [Dexie.js](https://dexie.org/) (IndexedDB)
- **Animações:** [Framer Motion](https://www.framer.com/motion/)
- **Internacionalização:** [next-intl](https://next-intl.dev/)
- **Hospedagem:** [Vercel](https://vercel.com/)

## Como Rodar Localmente

### Pré-requisitos
- Node.js (v18+ recomendado)
- Conta/projeto configurado no Supabase

### Passo a passo

```bash
# 1. Clone o repositório
git clone https://github.com/NathanSR/GymAux.git
cd GymAux

# 2. Instale as dependências
npm install

# 3. Configure as variáveis de ambiente
# Crie um arquivo .env.local com as chaves do seu projeto Supabase
# Exemplo:
# NEXT_PUBLIC_SUPABASE_URL=sua_url_aqui
# NEXT_PUBLIC_SUPABASE_ANON_KEY=sua_chave_aqui

# 4. Inicie o servidor de desenvolvimento
npm run dev
```

Acesse `http://localhost:3000` no navegador.

### Scripts Disponíveis

| Comando | Descrição |
|---|---|
| `npm run dev` | Inicia o servidor em modo de desenvolvimento |
| `npm run build` | Gera a build de produção |
| `npm run start` | Inicia a aplicação em modo de produção |
| `npm run lint` | Executa a verificação de código (lint) |

## Próximos Passos / Melhorias Planejadas

- [ ] Adicionar arquivo `.env.example` na raiz do repositório
- [ ] Adicionar testes automatizados (unitários e/ou E2E)
- [ ] Configurar pipeline de CI no GitHub Actions (`lint` + `build` + `test`)

## Autor

Desenvolvido por **Nathan** — [GitHub](https://github.com/NathanSR) · [LinkedIn](https://www.linkedin.com/in/nathansr/)
