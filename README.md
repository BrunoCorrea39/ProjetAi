# ProjetAí — Kanban escolar com tutoria por IA

> 🇬🇧 [Read in English](README.en.md)

Plataforma web para professores e alunos da educação básica gerenciarem trabalhos em grupo. O professor informa o tema e a IA divide o trabalho em tarefas equilibradas num quadro Kanban. Cada aluno tem um tutor de IA dentro da própria tarefa, que orienta com perguntas em vez de entregar a resposta pronta.

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Claude API](https://img.shields.io/badge/Claude_API-D97757?logo=anthropic&logoColor=white)

**🌐 Aplicação em produção:** https://projetai-utfpr.vercel.app/ · **📖 [Manual do usuário](MANUAL.md)** · **🎤 [Pitch](docs/Pitch-ProjetAi.pdf)**

> O backend está num plano gratuito que hiberna após inatividade. O primeiro acesso pode levar uns 30 segundos.

---

## O problema

Em trabalhos em grupo na escola, o professor gasta tempo dividindo o tema em partes justas, e é difícil acompanhar quem fez o quê. Do lado do aluno, IAs genéricas incentivam o "copia e cola": a resposta vem pronta e o aprendizado não acontece.

## A solução

| Para o professor | Para o aluno |
| --- | --- |
| Cria um trabalho informando tema, número de grupos, diretrizes e prazo | Vê as tarefas do grupo num quadro Kanban (A Fazer → Em Andamento → Concluído) |
| A IA gera as frentes de trabalho e distribui entre os integrantes | Conversa com um tutor de IA contextualizado na tarefa |
| Acompanha o progresso de cada grupo e lê os chats com a IA | O tutor responde com perguntas e pistas, nunca com a resposta pronta |
| Aprova pedidos de novas tarefas e lança notas | Pode pedir ao professor uma nova tarefa para o grupo |

### Telas

| Quadro Kanban do aluno | Tutor de IA dentro da tarefa |
| --- | --- |
| ![Quadro Kanban](docs/img/kanban-aluno.png) | ![Tutor de IA](docs/img/tutor-ia.png) |

No exemplo da direita, o aluno pede "Resolva o tema pra mim" e o tutor devolve perguntas que o levam a pesquisar e construir a resposta.

---

## Arquitetura

```mermaid
flowchart LR
    U[Navegador] --> F[Frontend SPA<br/>React + Vite + Tailwind<br/>Vercel]
    F -- REST + JWT --> B[API FastAPI<br/>Python 3.12<br/>Render]
    B -- SQLModel --> D[(PostgreSQL)]
    B -- HTTPS --> C[API da Anthropic<br/>Claude]
```

- **Frontend:** SPA em React com Vite e Tailwind CSS. As chamadas à API ficam centralizadas em `frontend/src/services/api.js`, que injeta o token e trata erros.
- **Backend:** FastAPI organizado em módulos (`routers/`, `models.py`, `schemas.py`, `auth.py`, `services.py`, `config.py`), com validação via Pydantic.
- **Autenticação:** JWT (HS256, validade de 8 h). Dependências como `get_current_user` e `require_professor` protegem as rotas por perfil (401 / 403).
- **Banco de dados:** PostgreSQL em produção e no Docker, com SQLite como fallback no desenvolvimento local. São seis entidades: `User`, `Project`, `Group`, `Task`, `TaskRequest` e `ChatMessage`.
- **IA:** a função `call_claude` chama a API de Mensagens da Anthropic. Ela é usada em dois fluxos: a divisão de tarefas (a IA devolve JSON, que é validado antes de gravar) e o tutor pedagógico (que usa o contexto da tarefa e o histórico do chat). Os dois têm fallback local, para o sistema funcionar mesmo sem chave de API.
- **Segredos:** nenhuma chave fica no repositório. Tudo vem de variáveis de ambiente (veja `backend/.env.example`).

---

## Como rodar

### Com Docker (recomendado)

Crie um `.env` na raiz, ao lado do `docker-compose.yml`:

```env
POSTGRES_USER=projetai
POSTGRES_PASSWORD=projetai
POSTGRES_DB=projetai
JWT_SECRET_KEY=uma-chave-secreta-forte
FRONTEND_ORIGINS=http://localhost:5173,http://127.0.0.1:5173
ANTHROPIC_API_KEY=sua-chave-da-claude-api
ANTHROPIC_MODEL=claude-haiku-4-5
```

```bash
docker compose up --build
```

- Frontend: http://127.0.0.1:5173
- API: http://127.0.0.1:8000 · Swagger: http://127.0.0.1:8000/docs

Para apagar o banco e recomeçar com os dados iniciais: `docker compose down --volumes`.

### Sem Docker

**Backend** (Python 3.12 ou 3.13):

```bash
cd backend
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

Sem `DATABASE_URL`, o backend cria `backend/projetai.db` (SQLite) com dados de exemplo. Sem `ANTHROPIC_API_KEY`, a IA usa o fallback local.

**Frontend** (Node 20.19+ ou 22.12+):

```bash
cd frontend
npm install
npm run dev
```

Se a API estiver em outra URL, crie `frontend/.env.local` com `VITE_API_URL=http://127.0.0.1:8000/api`.

### Usuários de demonstração

| Perfil | E-mail | Senha |
| --- | --- | --- |
| Professor | `professor@escola.com` | `123456` |
| Aluno | `aluno@escola.com` | `123456` |

### Deploy

- **Frontend (Vercel):** Root Directory `frontend`, preset Vite, variável `VITE_API_URL=https://SEU-BACKEND/api`.
- **Backend (Render ou outro host de containers):** `DATABASE_URL`, `JWT_SECRET_KEY`, `FRONTEND_ORIGINS`, `ANTHROPIC_API_KEY` e `ANTHROPIC_MODEL`.

---

## Estrutura

```
backend/
  app/
    main.py          # app FastAPI, CORS, startup
    config.py        # leitura das variáveis de ambiente
    database.py      # engine, criação das tabelas e seed
    models.py        # entidades SQLModel
    schemas.py       # contratos Pydantic com o frontend
    auth.py          # JWT e dependências de perfil
    services.py      # regras de negócio e integração com o Claude
    routers/         # auth, projects, calendar
frontend/
  src/
    pages/           # Login, DashboardAluno, DashboardProfessor
    components/      # student/, teacher/, layout/, common/
    services/api.js  # cliente HTTP
docs/                # pitch, prints e material das sprints
```

## Processo

O projeto foi desenvolvido em quatro sprints na disciplina de Desenvolvimento de Aplicações Web (UTFPR, 2026/1): planejamento e protótipo, frontend com dados mockados, backend + banco + IA e, por fim, deploy em produção. O material de cada etapa está em [`docs/sprints`](docs/sprints).

## Próximos passos

O ProjetAí continua como meu Trabalho de Conclusão de Curso. Nesta fase estão previstos:

- teste de carga simulando uma turma inteira usando o sistema ao mesmo tempo, para validar a concorrência na edição dos cartões;
- janela deslizante de contexto nas conversas com o tutor;
- painel de auditoria para o professor;
- troca do hash de senha para `bcrypt`/`argon2` e uso de *lifespan handlers* no FastAPI;
- avaliação de usabilidade (SUS) e aceitação (TAM) com professores.

## Equipe

- **Bruno Correa Borges Silva** — [GitHub](https://github.com/BrunoCorrea39)
- **Rafael Ribas de Lima** — [GitHub](https://github.com/ribasmar)

Engenharia de Computação · UTFPR, Câmpus Apucarana · Disciplina de Desenvolvimento de Aplicações Web, Prof. Luiz Rodrigues.
