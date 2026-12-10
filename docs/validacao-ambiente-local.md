# Validacao do ambiente local

Este roteiro ajuda a confirmar a inicializacao da stack antes de testar uma funcionalidade ou abrir um Pull Request.

## 1. Subir os servicos

Na raiz do repositorio, com o arquivo `.env` configurado:

```bash
docker compose up -d --build
docker compose ps
```

Confira se os containers de PostgreSQL, MongoDB, RabbitMQ, core-service, audit-worker e frontend estao em execucao. Os bancos e o RabbitMQ possuem healthchecks no Compose; aguarde ficarem saudaveis antes de investigar falhas dependentes.

## 2. Verificar os pontos de acesso

- Frontend: http://localhost:5173
- Documentacao interativa da API: http://localhost:8000/docs
- Painel de gerenciamento RabbitMQ: http://localhost:15672

A API tambem possui o endpoint de verificacao indicado no README:

```bash
curl http://localhost:8000/api/v1/health
```

Uma resposta HTTP de sucesso confirma que o endpoint respondeu; valide tambem o conteudo retornado e os servicos dos quais a funcionalidade depende.

## 3. Investigar falhas

Veja o estado dos containers:

```bash
docker compose ps
```

Consulte logs de um servico especifico (substitua o nome pelo servico do Compose):

```bash
docker compose logs --tail=100 core-service
docker compose logs --tail=100 frontend
```

Se a API nao iniciar, confira primeiro as variaveis obrigatorias no `.env`, conectividade com os bancos e mensagens de migracao. Nunca compartilhe logs contendo credenciais, tokens ou dados pessoais.

## 4. Antes de abrir o PR

- Reproduza o fluxo afetado no navegador ou na API.
- Verifique erros no console do navegador e nos logs.
- Registre passos de validacao e evidencias no Pull Request.
- Direcione o PR para `develop`, conforme o fluxo descrito no README.
