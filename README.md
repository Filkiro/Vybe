<p align="center">
  <img src="src/assets/logoAzul.png" alt="Logotipo Vybe" width="240" />
</p>

<h1 align="center">Vybe — Plataforma Digital para Músicos Independentes</h1>

<p align="center">
  <strong>Desenvolvimento de uma plataforma digital para ajudar na divulgação de músicos independentes da região de Jundiaí</strong><br />
  Trabalho de Conclusão de Curso — Técnico em Informática para a Internet (ETEC de Campo Limpo Paulista - CPS)
</p>

<p align="center">
  <a href="https://vybe-fawn.vercel.app/" target="_blank">
    <img src="https://img.shields.io/badge/Acessar_Plataforma-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Acessar na Vercel" />
  </a>
</p>

---

## Descrição

A **Vybe** é uma plataforma web desenvolvida para fortalecer a cena musical independente da região de Jundiaí–SP. O sistema resolve dois problemas centrais identificados na pesquisa de campo do projeto:

1. **Para músicos independentes:** a dificuldade em alcançar público, conquistar visibilidade frente a artistas já consolidados e estabelecer contato profissional com contratantes.
2. **Para organizadores de eventos:** a dificuldade de contato direto com artistas locais e a falta de informações centralizadas (portfólio, gênero musical, localização e disponibilidade) para contratação.

Em um único ambiente, a plataforma reúne perfis artísticos com portfólio de músicas e álbuns, feed da cena local, divulgação de eventos, busca com filtros/priorização de músicos e comunicação integrada por chat com envio de convites para apresentações.

---

## Acesso Online (Deploy)

A versão web da plataforma **Vybe** está hospedada e disponível para acesso diretamente pelo navegador através da **Vercel**:

- **Link da aplicação:** https://vybe-fawn.vercel.app/

---

## Equipe

- **Arthur Costa Chave** — `UI/UX`
- **Filipe Gomes dos Santos** — `Front-end/Back-end`
- **João Miguel de Campos Coimbra** — `QA/QC`

**Orientação:**
- Prof.ª Barbara Kathellen Andrade Porfirio
- Prof.ª Thaynara Cristina Maia dos Santos

---

## Tecnologias Utilizadas

| Ferramenta / Biblioteca | Versão Instalada | Finalidade no Projeto |
| --- | --- | --- |
| Node.js | `v26.13.0` | Runtime JavaScript local |
| npm | `v11.20.0` | Gerenciador de dependências |
| React | `v19.1.0` | Biblioteca base de UI |
| React Native | `v0.81.5` | Componentes nativos e primitivos visuais |
| React Native Web | `v0.21.2` | Compilação da interface para navegadores web |
| Expo | `v54.0.37` | Plataforma e ecossistema de compilação |
| Expo Router | `v6.0.24` | Roteamento nativo e URLs amigáveis |
| Supabase JS Client | `v2.112.4` (`^2.45.0`) | SDK de banco PostgreSQL, Auth e Realtime |
| Tailwind CSS | `v3.4.19` | Framework de classes utilitárias CSS |
| NativeWind | `v4.1.23` | Integração do Tailwind com React Native |
| TypeScript | `v5.9.3` | Superset tipado para o código-fonte |
| Zustand | `v4.5.7` | Gerenciamento de estado (Audio Player & Auth) |
| Lucide React Native | `v0.468.0` | Ícones da interface |
| **Vercel** | `Cloud` | Hospedagem e deploy contínuo da aplicação web |

- **Ferramentas de Apoio:** Visual Studio Code, Figma (prototipagem), Visual Paradigm (DCU) e MySQL Workbench (DER)

---

## Demonstração do Sistema

### Página Inicial (Home)
![Página Inicial do Vybe](design/image/home.png)
*Exibição de eventos em aberto, lançamentos em alta e artistas independentes da comunidade.*

### Conversas e Envio de Convites para Eventos
![Chat e Convite de Evento](design/image/chat.png)
*Comunicação direta entre organizadores e músicos com envio de convites interativos e atualização em tempo real.*

### Central de Criação (Músico e Organizador)
![Central de Criação](design/image/criarmusico.png)
*Publicação de faixas, álbuns, eventos e postagens no Feed da Cena com pré-visualização em tempo real.*

---

## Estrutura do Projeto

Os arquivos de documentação, modelagem, design e banco de dados do TCC estão organizados nos seguintes diretórios principais:

```text
Vybe/
├── database/    # Scripts SQL (tabelas, enums, políticas de RLS) e modelos de dados
├── design/      # Protótipos, diagramas, identidade visual e capturas de tela
├── docs/        # Documentação do TCC (questionário, fichamento, relatórios, etc.)
└── src/         # Arquivos do site
```

- **`/database`** — Contém os scripts SQL de estruturação do banco de dados no Supabase (criação de `ENUM`s, tabelas, chaves estrangeiras e políticas de segurança *Row Level Security — RLS*), além dos modelos de dados utilizados para replicar o ambiente.
- **`/design`** — Centraliza os artefatos visuais e de modelagem da interface e do sistema, como o protótipo de média fidelidade (Figma), Diagrama de Casos de Uso (DCU), Diagrama Entidade-Relacionamento (DER), identidade visual (logotipo e paleta) e as capturas de tela da aplicação desenvolvida.
- **`/docs`** — Reúne toda a documentação acadêmica e de pesquisa do TCC, incluindo o questionário aplicado à pesquisa de campo, fichamentos bibliográficos, levantamentos de requisitos e demais materiais escritos de apoio.
- **`/src`** — Código-fonte completo da plataforma web **Vybe**, reunindo a programação (telas, componentes, rotas e integração com o Supabase), estilização, recursos visuais (`assets`) e arquivos de configuração do projeto.

---

## Como Executar o Projeto (Passo a Passo)

### Pré-requisitos

- [Node.js](https://nodejs.org/) instalado (`v18+` recomendado)
- [Git](https://git-scm.com/) instalado
- Uma conta e projeto configurados no [Supabase](https://supabase.com/)

### 1. Clone o repositório

```bash
git clone https://github.com/Filkiro/Vybe.git
cd Vybe/src
```

### 2. Instale as dependências

```bash
npm install
```

### 3. Configure o Banco de Dados no Supabase

No painel do seu projeto no [Supabase](https://supabase.com/), acesse **SQL Editor** > **New query** e execute os scripts da pasta `/database` **exatamente nesta ordem**:

1. **`database/table.sql`** — Copie o conteúdo do arquivo, cole no SQL Editor e clique em **Run** para criar os tipos (`ENUM`), tabelas e chaves estrangeiras.
2. **`database/policy.sql`** — Em seguida, abra uma nova query, cole o conteúdo deste arquivo e clique em **Run** para ativar o *Row Level Security (RLS)* e aplicar as políticas de acesso.

### 4. Configure as variáveis de ambiente

Dentro da pasta `src/`, renomeie o arquivo `.env.exemple` para `.env` (removendo somente o `.exemple`) e insira as credenciais do seu projeto Supabase (disponíveis em **Project Settings > API**):

```env
EXPO_PUBLIC_SUPABASE_URL=[URL_DO_SUPABASE_PUBLICA]
EXPO_PUBLIC_SUPABASE_ANON_KEY=[ANON_KEY_DO_SUPABASE]
```

### 5. Execute o servidor de desenvolvimento

```bash
npx expo start -w
```

### 6. Acesse no navegador

Abra o endereço exibido no terminal (geralmente `http://localhost:8081`).

---

## Como Citar o Projeto

```text
CHAVE, Arthur Costa; SANTOS, Filipe Gomes dos; COIMBRA, João Miguel de Campos. Desenvolvimento de uma plataforma digital para ajudar na divulgação de músicos independentes da região de Jundiaí. 2026. 63 p. Trabalho de Conclusão de Curso (Técnico em Informática para a Internet) – ETEC de Campo Limpo Paulista, Centro Paula Souza, Campo Limpo Paulista, 2026.
```

---

## Contato e Documentação

Em caso de dúvidas sobre o projeto, entre em contato com a equipe:

- **Arthur Costa Chave:** arthur.chave@aluno.cps.sp.gov.br
- **Filipe Gomes dos Santos:** gomeslipeff8888@gmail.com
- **João Miguel de Campos Coimbra:** joao.coimbra2@aluno.cps.sp.gov.br

Para acessar o trabalho escrito do projeto no Repositório Institucional do Conhecimento do Centro Paula Souza:

- **RIC-CPS:** https://ric.cps.sp.gov.br/
