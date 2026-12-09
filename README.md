# pipeline-docker — Pipeline Docker com GitHub Actions

![Node.js](https://img.shields.io/badge/Node.js-16-339933?logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)

Demo de CI/CD: uma API Express mínima ("Hello, Docker!") empacotada em Docker, com um workflow do GitHub Actions que builda a imagem, testa o container e publica no Docker Hub a cada push na `main`.

## O que faz

- API Express com uma rota `GET /` que responde `Hello, Docker!`
- `dockerfile` com a imagem Node.js 16 e a aplicação na porta 3000
- Workflow `.github/workflows/docker-pipeline.yml` que, a cada push na `main`:
  1. Faz checkout do código
  2. Configura o Docker Buildx
  3. Builda a imagem `pipeline-docker`
  4. Testa o container (`docker run pipeline-docker npm test`)
  5. Faz login no Docker Hub (secrets `DOCKER_USERNAME` e `DOCKER_PASSWORD`)
  6. Publica a imagem (`docker push pipeline-docker`)

> Projeto de estudo/demo — não há demo online. O push para o Docker Hub só acontece com os secrets configurados no repositório.

## Stack

- Node.js 16
- Express 4
- Docker
- GitHub Actions

## Como rodar

### Local (Node.js)

```bash
npm install
npm start
```

Acesse http://localhost:3000 — deve responder `Hello, Docker!`

### Com Docker

```bash
docker build -t pipeline-docker .
docker run -p 3000:3000 pipeline-docker
```

## Endpoints

| Método | Rota | Resposta |
| ------ | ---- | -------- |
| GET | `/` | `Hello, Docker!` |

## Estrutura

```
.
├── index.js                              # API Express (GET /)
├── dockerfile                            # Imagem Node 16, porta 3000
├── .github/workflows/docker-pipeline.yml # CI/CD: build, teste e push
├── package.json
└── package-lock.json
```
