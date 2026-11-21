# Como Rodar Localmente

Requisitos: **Python 3.14**, **Node 24** com **pnpm 9**, e **PostgreSQL** (18 recomendado). Os comandos partem da raiz do repositório.

## Backend

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r apps/backend/requirements.txt
```

Copie `apps/backend/.env.example` para `apps/backend/.env` e preencha:

- `DATABASE_URL` — ex.: `postgresql+psycopg2://usuario:senha@localhost:5432/talentix`
- `JWT_SECRET_KEY` — uma chave aleatória com pelo menos 32 caracteres
- `JEV_ENABLED` / `JEV_SECRET_KEY` — opcionais; sem o Jev, a análise usa só a busca por termos

Crie as tabelas e suba a API:

```powershell
cd apps/backend; alembic upgrade head; cd ../..
uvicorn apps.backend.main:app --reload
```

A API sobe em `http://localhost:8000` (documentação em `/docs`). Os currículos ficam em `apps/backend/uploads/`, fora do git.

## Frontend

```powershell
cd apps/web
pnpm install
pnpm dev
```

Abre em `http://localhost:5173`; as chamadas a `/api` são repassadas para `localhost:8000`.

## Testes

```powershell
python -m pytest apps/backend/tests --cov     # backend, falha abaixo de 75%
cd apps/web; pnpm test:coverage               # frontend, falha abaixo de 25%
```

Os testes de API usam o PostgreSQL do `.env` dentro de uma transação desfeita ao fim de cada teste: nenhum dado fica no banco, e o Jev real nunca é chamado.

## Com Docker

```powershell
docker build -f apps/backend/Dockerfile -t talentix-api .
docker build -t talentix-web apps/web
```

São as mesmas imagens publicadas na Azure. Ver [[Deploy e Infraestrutura]].
