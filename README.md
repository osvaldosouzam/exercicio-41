# Exercício 4.1 — API REST de uma aplicação de TODO list (POST/GET/PUT)

**Aluno:** Osvaldo Souza Meneze Junior
**Disciplina:** IDP-TD 2026
**Framework usado:** FastAPI + Uvicorn

---

## O que esta API faz

API REST que serve de **backend de uma aplicação de TODO list** — gerencia
**tarefas** (`{id, titulo, concluida}`), com armazenamento em memória, rodando em
`http://localhost:8000`. Implementa POST (criar), GET (ler) e
PUT (atualizar), seguindo o contrato do [tutorial_4.1.md](https://github.com/alexlopespereira/idp_governodigital/blob/dc3e0cc68a28c7e4c56cfa7ee4034390d6568ef8/exercicios/tutorial_4.1.md#3-contrato-da-api-obrigatório--o-autograder-depende-disto).

## Estrutura

- [app/main.py](app/main.py) — implementação da API
- [requirements.txt](requirements.txt) — dependências (`fastapi`, `uvicorn`)
- [`.autograde-exercise`](.autograde-exercise) — marcador do autograder (conteúdo: `4.1`)

## Como rodar

```bash
pip install -r requirements.txt
uvicorn app.main:app --port 8000
```

## Como validar

Com a API rodando (recém-reiniciada, store vazio), em outro terminal dentro do repo:

```bash
autograde validar 4.1
```

## Endpoints

| Método | Rota | Descrição |
|---|---|---|
| GET | `/health` | liveness — `{"status":"ok"}` |
| POST | `/tarefas` | cria tarefa a partir de `{"titulo": "..."}` |
| GET | `/tarefas/{id}` | lê uma tarefa (404 se não existe) |
| GET | `/tarefas` | lista todas |
| PUT | `/tarefas/{id}` | atualiza `titulo` e `concluida` |

## Decisões de implementação

- **Framework:** FastAPI com Pydantic para validação automática dos payloads JSON (`TarefaIn` e `TarefaUpdate`) e serialização tipada (`concluida` sempre booleano JSON `false`/`true`).
- **Armazenamento em memória:** dicionário Python `_tarefas: dict[int, dict]` indexado por `id` inteiro autoincrementado a partir de `1` (`_proximo_id`), zerado ao reiniciar o servidor conforme exigido pelo contrato.
- **Tratamento de erro (404):** `HTTPException(status_code=404, detail="Tarefa não encontrada")` sempre que o `id` solicitado em `GET /tarefas/{id}` ou `PUT /tarefas/{id}` não existir em `_tarefas`.
