# Aula 01 – Revisão + API Gateway & Proxy Reverso

**Disciplina:** Microservice and Web Engineering
**Curso:** Sistemas de Informação – FIAP
**Prof.:** José Romualdo da Costa Filho
**Turma:** 3SIZ – 2026/1

---

## Conteúdo desta aula

- Revisão do 1o semestre
- O que é um API Gateway?
- Níveis de Gateway: Layer 3/4 (Rede) vs Layer 7 (Aplicação)
- Proxy Reverso vs Proxy Direto
- Nginx como Proxy Reverso
- Traefik como Proxy Cloud-Native
- Comparação de soluções de API Gateway

## Exercício Prático

Nesta aula, vamos configurar o **Nginx como Proxy Reverso** para rotear requisições para duas APIs diferentes rodando em containers Docker.

### Pré-requisitos

- [Docker](https://docs.docker.com/get-docker/) instalado
- [Docker Compose](https://docs.docker.com/compose/install/) instalado

### Como executar

```bash
cd exercicio-gateway
docker compose up -d
```

### Testando

```bash
# Testar Serviço A
curl http://localhost/servico-a

# Testar Serviço B
curl http://localhost/servico-b

# Verificar o header customizado X-Gateway
curl -i http://localhost/servico-a
```

### Parando os containers

```bash
docker compose down
```

## Estrutura do projeto

```
exercicio-gateway/
├── docker-compose.yml   # Orquestração dos containers
└── nginx.conf           # Configuração do Nginx como proxy reverso
```

## Desafio

Adicione um **terceiro serviço** (Serviço C) ao exercício e configure a rota `/servico-c` no Nginx.

---

> **Slides da aula:** acesse via o portal de aulas da disciplina.
