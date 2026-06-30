# Emi Mood Server

Servidor HTTP minimalista para registrar e transmitir o humor do dia em tempo real. Construído com [Express](https://expressjs.com/) e Server-Sent Events (SSE).

O humor é válido apenas para o dia atual — à meia-noite ele é automaticamente resetado.

## Requisitos

- [Node.js](https://nodejs.org/) 18 ou superior

## Instalação

```bash
npm install
```

## Como rodar

```bash
npm start
```

O servidor sobe em `http://localhost:3001` por padrão. Para usar outra porta, defina a variável de ambiente `PORT` (veja `.env.example`).

## Endpoints

| Método | Rota                | Descrição                                              |
| ------ | ------------------- | ------------------------------------------------------ |
| `GET`  | `/api/mood`         | Retorna o humor atual do dia.                          |
| `POST` | `/api/mood`         | Define o humor do dia. Body: `{ "moodId": "needy" }`.  |
| `GET`  | `/api/mood/stream`  | Stream SSE com atualizações de humor em tempo real.    |

### Exemplos

Consultar o humor atual:

```bash
curl http://localhost:3001/api/mood
```

Definir o humor:

```bash
curl -X POST http://localhost:3001/api/mood \
  -H "Content-Type: application/json" \
  -d '{ "moodId": "happy" }'
```

Acompanhar atualizações em tempo real:

```bash
curl http://localhost:3001/api/mood/stream
```

## Persistência

O estado é salvo localmente no arquivo `mood-data.json`, gerado automaticamente em tempo de execução. Esse arquivo é ignorado pelo Git.

## Licença

Distribuído sob a licença MIT. Veja [LICENSE](LICENSE) para mais detalhes.
