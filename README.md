# Sistema Event-Driven com Hyperf

Um mini-sistema de aprendizado baseado em arquitetura orientada a eventos (event-driven) usando Hyperf, RabbitMQ, PostgreSQL e Redis.

## 📋 Sobre o Projeto

Este projeto implementa um sistema de pedidos distribuído com as seguintes funcionalidades:

- **API de Pedidos**: Endpoint REST para criação de pedidos
- **Sistema de Mensageria**: Utiliza RabbitMQ para comunicação assíncrona entre serviços
- **Processamento de Pedidos**: Consumer que processa pedidos (simulando pagamento, controle de estoque, etc.)
- **Sistema de Notificações**: Consumer dedicado para envio de notificações via email/log

## 🏗️ Arquitetura

```
┌─────────────────┐    ┌──────────────┐    ┌─────────────────────┐
│   API Pedidos   │───▶│   RabbitMQ   │───▶│ Serviço Processamento│
│   (Endpoint)    │    │   (Queue)    │    │    (Consumer)       │
└─────────────────┘    └──────────────┘    └─────────────────────┘
                              │
                              ▼
                       ┌─────────────────────┐
                       │ Serviço Notificação │
                       │    (Consumer)       │
                       └─────────────────────┘
```

## 🛠️ Stack Tecnológica

- **Framework**: Hyperf (PHP)
- **Message Broker**: RabbitMQ
- **Banco de Dados**: PostgreSQL 15
- **Cache**: Redis 7
- **Containerização**: Docker & Docker Compose

## 📦 Pré-requisitos

- Docker
- Docker Compose
- Git

## 🚀 Como Executar o Projeto

### 1. Clone o Repositório

```bash
git clone <url-do-repositorio>
cd <nome-do-projeto>
```

### 2. Configure o Ambiente

Crie o arquivo `.env` baseado no `.env.example` (se existir) ou configure as variáveis necessárias:

```bash
cp .env.example .env  # se o arquivo existir
```

### 3. Construa e Execute os Containers

```bash
# Constrói as imagens e inicia todos os serviços
docker-compose up -d --build
```

### 4. Verifique se os Serviços Estão Rodando

```bash
# Verifica o status dos containers
docker-compose ps

# Visualiza os logs da aplicação
docker-compose logs -f app
```

### 5. Acesse os Serviços

- **Aplicação Hyperf**: http://localhost:9501
- **RabbitMQ Management**: http://localhost:15672
  - Usuário: `guest`
  - Senha: `guest`
- **PostgreSQL**: localhost:5432
  - Usuário: `hyperf`
  - Senha: `hyperf`
  - Database: `hyperf`
- **Redis**: localhost:6379

## 📁 Estrutura do Projeto

```
├── app/
│   ├── Controller/     # Controllers da API
│   ├── Model/         # Models do banco de dados
│   ├── Job/           # Jobs/Consumers do RabbitMQ
│   └── Service/       # Serviços de negócio
├── config/            # Configurações do Hyperf
├── database/
│   └── migrations/    # Migrações do banco
├── docker-compose.yml # Configuração dos containers
├── Dockerfile        # Imagem da aplicação
└── README.md
```

## 🔧 Comandos Úteis

### Gerenciamento de Containers

```bash
# Iniciar os serviços
docker-compose up -d

# Parar os serviços
docker-compose down

# Rebuildar a aplicação
docker-compose up -d --build app

# Ver logs em tempo real
docker-compose logs -f

# Acessar o container da aplicação
docker-compose exec app bash
```

### Comandos da Aplicação

```bash
# Executar migrações
docker-compose exec app php bin/hyperf.php migrate

# Limpar cache
docker-compose exec app php bin/hyperf.php cache:clear

# Iniciar consumers manualmente
docker-compose exec app php bin/hyperf.php start
```

## 📡 Endpoints da API

### Criar Pedido

```http
POST /api/orders
Content-Type: application/json

{
    "customer_name": "João Silva",
    "customer_email": "joao@example.com",
    "items": [
        {
            "product_id": 1,
            "quantity": 2,
            "price": 29.99
        }
    ]
}
```

## 🔄 Fluxo de Funcionamento

1. **Cliente faz requisição** para criar pedido via API REST
2. **API valida dados** e salva pedido no banco PostgreSQL
3. **API publica mensagem** na fila do RabbitMQ
4. **Consumer de processamento** consome a mensagem e:
   - Simula validação de pagamento
   - Verifica estoque
   - Atualiza status do pedido
5. **Consumer de notificação** processa e envia:
   - Email de confirmação
   - Logs do sistema

## 🐛 Troubleshooting

### Problemas Comuns

**Container não sobe:**
```bash
# Verificar logs detalhados
docker-compose logs app

# Rebuildar do zero
docker-compose down -v
docker-compose up -d --build
```

**Erro de conexão com banco:**
```bash
# Verificar se o PostgreSQL está rodando
docker-compose ps postgres

# Verificar logs do PostgreSQL
docker-compose logs postgres
```

**RabbitMQ não conecta:**
```bash
# Verificar status do RabbitMQ
docker-compose logs rabbitmq

# Acessar management interface
# http://localhost:15672
```

## 🧪 Testes

```bash
# Executar testes unitários
docker-compose exec app php bin/hyperf.php test

# Executar teste específico
docker-compose exec app vendor/bin/phpunit tests/Unit/OrderTest.php
```

## 📚 Recursos Adicionais

- [Documentação do Hyperf](https://hyperf.wiki/)
- [RabbitMQ Tutorials](https://www.rabbitmq.com/tutorials.html)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)

## 🤝 Contribuindo

1. Fork o projeto
2. Crie sua feature branch (`git checkout -b feature/nova-feature`)
3. Commit suas mudanças (`git commit -am 'Adiciona nova feature'`)
4. Push para a branch (`git push origin feature/nova-feature`)
5. Abra um Pull Request

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

**Desenvolvido para fins de aprendizado de arquitetura event-driven** 🚀