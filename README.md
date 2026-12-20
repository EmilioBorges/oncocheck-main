# OncoCheck ML — Classificação de Diagnóstico de Câncer de Mama

Aplicação full-stack desacoplada para classificação binária de amostras celulares (**Maligno = 1** / **Benigno = 0**) baseada no *Wisconsin Breast Cancer Dataset*. O sistema utiliza uma Árvore de Decisão pré-treinada e serializada em `.joblib` (**97,37% de acurácia** no conjunto de teste), persistência em **SQLite** otimizado com modo **WAL**, CRUD completo com reclassificação automática na edição, filtros e paginação server-side, testes automatizados com **Pytest** e orquestração com **Docker Compose**.

> **Aviso:** Projeto desenvolvido exclusivamente para fins educacionais e acadêmicos. Não substitui avaliação, exame ou diagnóstico médico profissional.

---

## Arquitetura do Projeto

```mermaid
flowchart LR
    U[Navegador do Usuário] -->|HTTP :5500| NX[Container front - Nginx Alpine]
    NX -->|Estáticos| UI[HTML5 / CSS3 / Vanilla JS]
    NX -->|Proxy Reverso /api/*| API[Container back - FastAPI :8000]
    API -->|Healthcheck /api/health| NX
    API -->|joblib.load no startup| ML[(model/modelo_cancer_mama.joblib)]
    API <-->|SQLite WAL + Índices + Paginação| DB[(back/data/avaliacoes.db)]
```

### Fluxo de Inicialização
1. Durante o `docker compose build`, o backend executa `train.py` uma única vez e gera o artefato `modelo_cancer_mama.joblib` com metadados de versão (`sklearn_version`, `trained_at`, `accuracy`).
2. Ao subir, o container `oncocheck-back` carrega o modelo em memória (~1,35 ms) e inicializa o banco SQLite em `back/data/avaliacoes.db`.
3. O Docker valida o `healthcheck` em `GET /api/health`. Somente após o backend estar `healthy`, o container `oncocheck-front` (Nginx) é iniciado, evitando erros `502 Bad Gateway` no primeiro acesso.

---

## Tecnologias Utilizadas

| Camada | Tecnologias |
| :--- | :--- |
| **Backend & API** | Python 3.12, FastAPI, Uvicorn, Pydantic |
| **Machine Learning** | Scikit-Learn (`DecisionTreeClassifier`), Joblib, NumPy, Pandas |
| **Testes Automatizados** | Pytest, FastAPI TestClient (HTTPX) |
| **Banco de Dados** | SQLite 3 (modo WAL, índices em `nome` e `diagnostico`, paginação server-side) |
| **Frontend** | HTML5, CSS3, JavaScript (Vanilla JS), Fetch API |
| **Proxy & Infraestrutura** | Nginx (Alpine), Docker, Docker Compose |
| **Documentação da API** | OpenAPI 3.1 / Swagger UI |

---

## Estrutura de Pastas

```text
Projeto cancer Mama/
├── .gitignore
├── docker-compose.yml
├── README.md                  # Documentação principal (este arquivo)
├── back/                      # API REST, treinamento ML, testes e persistência SQLite
│   ├── data/                  # Banco avaliacoes.db (mapeado via bind mount)
│   ├── model/                 # Artefato modelo_cancer_mama.joblib
│   ├── tests/                 # Testes automatizados (Pytest)
│   │   └── test_api.py
│   ├── Dockerfile
│   ├── train.py
│   ├── app.py
│   ├── openapi.yaml
│   ├── requirements.txt
│   └── README.md
└── front/                     # Interface web e configuração do proxy Nginx
    ├── Dockerfile
    ├── nginx.conf
    ├── index.html
    ├── style.css
    ├── app.js
    └── README.md
```

---

## Como Iniciar e Finalizar o Projeto no Docker

### Pré-requisitos
* **Docker Desktop** instalado e em execução (Windows/macOS) ou **Docker Engine + Docker Compose** (Linux/WSL2).

### Iniciar o projeto (primeira execução ou após alterações de código)
Na pasta raiz do projeto, execute:

```bash
docker compose up -d --build
```

Para acompanhar o status dos containers e confirmar que o backend está `healthy`:

```bash
docker compose ps
```

### Visualizar logs em tempo real (opcional)
```bash
docker compose logs -f
```

### Finalizar o projeto
Para parar e remover os containers mantendo os dados salvos em `back/data/avaliacoes.db`:

```bash
docker compose down
```

Para parar, remover containers e reconstruir tudo do zero sem cache:

```bash
docker compose down --remove-orphans
docker compose build --no-cache
docker compose up -d
```

---

## Links de Acesso (com Docker em execução)

| Serviço | URL | Descrição |
| :--- | :--- | :--- |
| **Aplicação Web (Frontend)** | `http://localhost:5500` | Interface para classificação, filtros, paginação, edição e exclusão |
| **Documentação Swagger UI** | `http://localhost:8000/docs` | Testes interativos dos endpoints da API |
| **Swagger via Proxy Nginx** | `http://localhost:5500/docs` | Acesso à documentação pela mesma porta do frontend |
| **Healthcheck da API** | `http://localhost:8000/api/health` | Status do servidor, artefato `.joblib`, versão do sklearn e acurácia |
| **Especificação OpenAPI** | `http://localhost:8000/openapi.json` | Contrato JSON da API |

---

## Documentação Detalhada dos Módulos
* **Backend:** consulte [`back/README.md`](./back/README.md)
* **Frontend:** consulte [`front/README.md`](./front/README.md)
