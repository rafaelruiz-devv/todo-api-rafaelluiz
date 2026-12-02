# API de Tarefas

**Aluno(a):** _(Rafael Luiz Soares Ruiz)_

API de gestão de tarefas feita com Node.js, Express e MySQL, no padrão MVC.

## Como rodar

1. `npm install`
2. Copie o arquivo `.env.example` para `.env` e coloque a senha do seu MySQL.
3. No MySQL Workbench, abra e rode o arquivo `src/database/todo.sql` (raio ⚡).
4. `npm run dev` → o terminal mostra `Conectado ao MySQL!`.
5. Para conferir a API, em outro terminal: `npm run conferir`.

## Endpoints

_(Sprint 2: uma linha para cada rota da API)_

| Método | Rota | O que faz | Status de sucesso |
|---|---|---|:---:|
| GET | /tarefas | _(Lista todas as tarefas)_ | 200 |
| GET | /tarefas/:id | _(Busca uma tarefa pelo ID)_ | 200 |
| POST | /tarefas | _(Cadastra uma tarefa)_ | 201 |
| PUT | /tarefas/:id | _(Substitui os dados de uma tarefa)_ | 200 |
| PATCH | /tarefas/:id | _(Altera somente os campos enviados)_ | 200 |
| DELETE | /tarefas/:id | _(Apaga uma tarefa)_ | 204 |
| GET | /categorias | _(Lista todas as categorias)_ | 200 |
| GET | /categorias/:id | _(Busca uma categoria pelo ID)_ | 200 |
| POST | /categorias | _(Cadastra uma categoria)_ | 201 |
| DELETE | /categorias/:id | _(Apaga uma categoria)_ | 204 |
| PUT | /categorias/:id | _(Altera o nome de uma categoria (bônus B2))_ | 200 |
| PATCH | /categorias/:id | _(Altera o nome de uma categoria (bônus B2))_ | 200 |
| GET | /tarefas?status=fazendo | _(Filtra tarefas pelo status (bônus B1))_ | 200 |
| GET | /tarefas?prioridade=alta | _(Filtra tarefas pela prioridade (bônus B1))_ | 200 |


## Diagrama de classes

![Diagrama de classes](docs/diagrama.drawio.png)

---

# Acompanhamento do projeto

**Quadro usado:** _(GitHub Projects)_

## Sprint 1 — Tarefas

**Quadro no início:**

![Quadro no início do Sprint 1](docs/sprint1-inicio.png)

**Quadro no fim:**

![Quadro no fim do Sprint 1](docs/sprint1-fim.png)

**Placar do `npm run conferir`:** Sprint 1: _(14)_ de 14 · Bônus: _(2)_ de 5

## Sprint 2 — Categorias e relacionamento

**Quadro no início:**

![Quadro no início do Sprint 2](docs/sprint2-inicio.png)

**Quadro no fim:**

![Quadro no fim do Sprint 2](docs/sprint2-fim.png)

**Placar do `npm run conferir`:** Sprint 1: _(14)_ de 14 · Sprint 2: _(8)_ de 8 · Bônus: _(3)_ de 5

## Reflexão final

- **O que aprendi:** _(A desenvolver uma API inteira sozinho)_
- **O que foi mais difícil:** _(Ver todos os postman, funcionando.)_
- **O que eu faria diferente:** _(Acho que não faria nada diferente, seguiria a mesma lógica.)_
