
---

# 🚀 Event-Driven Architecture com Spring Boot + RabbitMQ

## 📌 Visão Geral

Projeto de estudo e simulação de uma **arquitetura distribuída baseada em eventos (EDA)** utilizando Spring Boot e RabbitMQ.

O sistema simula o ciclo completo de um pedido, desde a criação até o envio de e-mail, passando por processamento assíncrono e desacoplado entre serviços.

---

## 🧠 Objetivo

Construir um fluxo realista de microsserviços com foco em:

* Assincronicidade
* Escalabilidade
* Resiliência
* Observabilidade
* Rastreabilidade ponta a ponta

---

## 🏗️ Arquitetura

### 🔁 Fluxo de eventos

```text
CLIENT
  ↓
OrderController
  ↓
OrderService
  ↓
PostgreSQL
  ↓
OrderEventPublisher
  ↓
RabbitMQ
  ↓
PaymentConsumer
  ↓
PaymentProcessedEvent
  ↓
EmailConsumer
  ↓
Email enviado
```

---

## 🧭 Correlation ID (MDC)

Cada requisição recebe um identificador único para rastreamento distribuído.

```java
MDC.put("correlationId", UUID.randomUUID().toString());
```

### Benefícios

* Debug distribuído
* Observabilidade
* Rastreamento de eventos

---

## 🪵 Logs Estruturados

### ❌ Anti-pattern

```java
log.info("Pedido criado " + id);
```

### ✅ Padrão recomendado

```java
log.info("event=order_created orderId={} status=success", id);
```

---

## 📦 Componentes

### 🎯 Controller

* Entrada HTTP
* Geração de Correlation ID
* Delegação para Service

---

### 🧠 Service

* Regras de negócio
* Persistência
* Publicação de eventos

---

### 📤 Publisher

* Publicação no RabbitMQ
* Conversão de eventos

---

### 📥 Consumers

#### 💳 PaymentConsumer

* Processa pagamento
* Gera evento de pagamento

#### 📧 EmailConsumer

* Envia e-mail de confirmação

---

## 🎉 Eventos

### 🟢 OrderCreatedEvent

* orderId
* amount
* correlationId

### 🔵 PaymentProcessedEvent

* orderId
* correlationId

---

## 🗄️ Banco de Dados

**PostgreSQL**

Tabela: `orders`

* id (UUID)
* amount
* status
* createdAt
* updatedAt
* version (optimistic locking)

---

## ⚙️ Configuração

### PostgreSQL

```properties
spring.datasource.url=jdbc:postgresql://localhost:5433/appdb
spring.datasource.username=admin
spring.datasource.password=admin
```

### RabbitMQ

* Host: localhost
* Port: 5672
* User: guest
* Pass: guest

---

## 🔄 Concorrência

* PaymentConsumer: 5–20 threads
* EmailConsumer: 1–5 threads

---

## 🔥 Problemas comuns

### ❌ PostgreSQL não conecta

**Causas:**

* Container parado
* Porta errada (5433)

**Solução:**

* Subir Docker
* Validar conexão

---

## 🚀 Boas Práticas Aplicadas

* ✔ Event-Driven Architecture
* ✔ Mensageria com RabbitMQ
* ✔ Logs estruturados
* ✔ Correlation ID (MDC)
* ✔ Retry / DLQ
* ✔ Concorrência controlada
* ✔ Arquitetura desacoplada

---

## 🏁 Conclusão

Este projeto simula uma arquitetura real de produção com foco em:

* Escalabilidade
* Resiliência
* Observabilidade
* Baixo acoplamento
* Padrões modernos de sistemas distribuídos

