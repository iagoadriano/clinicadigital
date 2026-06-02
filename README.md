# clinicadigital — E-Digital SaaS

SaaS de **gestão de clínicas médicas**: cadastro de pacientes e profissionais, agenda de
atendimentos, prontuário eletrônico, CRM com funil de relacionamento e módulo financeiro.

> **Status do projeto (honesto):** o núcleo funciona de ponta a ponta (autenticação, pacientes,
> profissionais, agenda, prontuário e CRM). Módulos como **Financeiro completo, BI/Relatórios e
> integrações (WhatsApp/n8n)** ainda estão parciais e em evolução. Não é, ainda, um produto comercial
> "pronto" — é uma base sólida e funcional, em construção módulo a módulo.

---

## Duas formas de rodar

Este repositório suporta dois caminhos. Escolha um:

### A) Aplicação tradicional (Django + React) — roda localmente
Backend em **Django REST Framework** (banco **SQLite** em desenvolvimento, sem dependências externas
obrigatórias) e frontend em **React + Vite**. Ideal para rodar e testar na sua máquina.

➡️ Passo a passo completo: **[`GUIA_DE_EXECUCAO.md`](GUIA_DE_EXECUCAO.md)**

Resumo:
```bash
# Backend
cd backend
python -m venv venv && venv\Scripts\activate     # Windows
pip install -r requirements.txt
python manage.py migrate
python manage.py seed_demo                        # dados de demonstração
python manage.py runserver                        # http://localhost:8000

# Frontend (em outro terminal)
cd frontend
npm install
copy .env.example .env
npm run dev                                       # http://localhost:5173
```
Login de demonstração: **admin@demo.com / Admin@12345**

### B) Base44 (construção via prompt) — roda na nuvem do Base44
O Base44 é um BaaS: ele **substitui** o backend Django (dados viram *entities*, autenticação via
`base44.auth`, lógica de servidor em *backend functions*). O app é construído **descrevendo via prompt**
o que se quer, e a IA do Base44 gera as telas e os dados.

➡️ Como construir, passo a passo: **[`base44/PROMPTS_BASE44.md`](base44/PROMPTS_BASE44.md)**
➡️ Arquitetura e mapeamento Django → Base44: **[`base44/GUIA_BASE44.md`](base44/GUIA_BASE44.md)**
➡️ Especificação das entidades (schemas): **[`base44/entities/`](base44/entities/)**

---

## Estrutura do repositório

```
clinicadigital/
├── backend/                 # API Django REST (auth JWT, multi-tenant, SQLite em dev)
│   ├── accounts/            # usuários e autenticação
│   ├── tenants/             # clínicas (multi-tenant) e temas
│   ├── patients/            # pacientes
│   ├── professionals/       # profissionais de saúde
│   ├── scheduling/          # salas, agendamentos, disponibilidade
│   ├── ehr/                 # prontuário: notas, documentos, receitas
│   ├── crm/                 # funil de relacionamento, modelos e mensagens
│   ├── financial/           # faturas, itens, métodos de pagamento
│   ├── communication/       # notificações
│   ├── core/                # settings e urls
│   └── requirements.txt
├── frontend/                # React + Vite (páginas, contexts, serviços de API)
├── base44/                  # Tudo para rodar no Base44 (via prompt)
│   ├── PROMPTS_BASE44.md     # playbook de prompts (cole no construtor do Base44)
│   ├── GUIA_BASE44.md        # arquitetura e de-para Django→Base44
│   ├── entities/             # 15 schemas de entidades (JSON)
│   ├── client/               # cliente do @base44/sdk
│   └── examples/             # padrão de porte (serviço + auth)
├── GUIA_DE_EXECUCAO.md      # como rodar a versão Django + React
└── README.md
```

## Stack

- **Backend:** Python · Django 4.2 · Django REST Framework · SimpleJWT · SQLite (dev)
- **Frontend:** React · Vite · React Router · Axios
- **Base44 (opção B):** `@base44/sdk` · entities · auth · backend functions

## Configuração / segredos

Não há segredos versionados. Use os modelos de ambiente:
- `backend/.env.example` → `DJANGO_SECRET_KEY`, `DJANGO_DEBUG`, `DJANGO_ALLOWED_HOSTS`
- `frontend/.env.example` → `VITE_API_BASE_URL`

Em desenvolvimento, os valores padrão já funcionam para `localhost`.

## Roadmap

- [x] Autenticação (JWT)
- [x] Pacientes (CRUD + busca)
- [x] Profissionais e Salas
- [x] Agendamento
- [x] Prontuário (notas, receitas, documentos)
- [x] CRM (funil, interações, modelos de mensagem)
- [ ] Financeiro completo (faturas, NFSe, fluxo de caixa)
- [ ] BI / Relatórios
- [ ] Integrações WhatsApp / n8n
- [ ] Versão Base44 publicada

## Licença

Projeto privado. Todos os direitos reservados.
