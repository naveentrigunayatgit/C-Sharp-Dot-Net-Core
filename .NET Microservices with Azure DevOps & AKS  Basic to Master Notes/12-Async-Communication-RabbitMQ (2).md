# 🐇 Section 12: Async Microservice Communication using RabbitMQ

> **🔰 Beginner Tip:** Synchronous HTTP is like a phone call 📞 (you wait on the line). **RabbitMQ** is like a Post Office 📮! The Products Service drops a letter into a postbox (*"Hey, Product #123 changed its name!"*) and immediately moves on with its day. The Post Office routes the letter to the Orders Service's mailbox (`Queue`), which reads it in the background!

---

## 📌 12.1 Introduction to RabbitMQ (Theory)

### 🎬 Animated Explanation: How RabbitMQ Works

```mermaid
flowchart LR
    Prod["📦 Products Service<br>(Publisher)"] -->|1. Publish Message<br>+ Routing Key| Ex["🔀 Exchange<br>(products.exchange)"]
    Ex -->|2. Binding Rule Match| Q1["📬 Queue 1<br>(orders.product.update.name)"]
    Ex -->|2. Binding Rule Match| Q2["📬 Queue 2<br>(notifications.queue)"]
    Q1 -->|3. Consume & Delete| Cons1["🛒 Orders Service<br>(Consumer)"]
    Q2 -->|3. Consume & Delete| Cons2["📧 Mailing Service<br>(Consumer)"]
```

### 🔑 Core RabbitMQ Terminology

| Term | Real-World Analogy | What It Does |
|------|-------------------|--------------|
| **📤 Producer / Publisher** | Person mailing a letter | Microservice that creates & sends a message (`Products Service`) |
| **🔀 Exchange** | Post Office sorting room | Receives messages from Producer and routes them to Queues |
| **🔗 Binding** | Mail sorting rule | Rule linking an Exchange to a Queue (often using a Binding Key) |
| **📬 Queue** | Recipient's mailbox | FIFO buffer that holds messages until a Consumer reads them |
| **📥 Consumer** | Person opening their mail | Microservice that listens to a Queue and processes messages (`Orders Service`) |

> 💡 **Important Rule:** Publishers NEVER send messages directly to a Queue! Publishers **only** publish to an **Exchange**. Consumers create **Queues** and bind them to the Exchange.

---

## 📌 12.2 The 4 Types of RabbitMQ Exchanges

### 🎬 Visual Comparison of Exchange Types

```
1️⃣ DIRECT EXCHANGE (Exact Routing Key Match)
   Publisher sends RoutingKey: "product.update.name"
   ├──► Queue A (BindingKey: "product.update.name")  ✅ DELIVERED!
   └──► Queue B (BindingKey: "product.delete")       ❌ Ignored

2️⃣ FANOUT EXCHANGE (Broadcast to ALL Bound Queues — Ignores Keys!)
   Publisher sends Message (no routing key needed)
   ├──► Queue A  ✅ DELIVERED!
   ├──► Queue B  ✅ DELIVERED!
   └──► Queue C  ✅ DELIVERED!

3️⃣ TOPIC EXCHANGE (Wildcard Pattern Matching: * and #)
   * = matches EXACTLY ONE word
   # = matches ZERO OR MORE words
   Publisher sends RoutingKey: "product.update.name"
   ├──► Queue A (BindingKey: "product.update.*")     ✅ DELIVERED!
   ├──► Queue B (BindingKey: "product.#")            ✅ DELIVERED!
   └──► Queue C (BindingKey: "order.*")              ❌ Ignored

4️⃣ HEADERS EXCHANGE (Matches Key-Value Dictionary Headers Instead of Routing Key)
   Publisher sends Headers: { "event": "product.update", "format": "json" }
   ├──► Queue A ("x-match": "all" ──► ALL headers must match)
   └──► Queue B ("x-match": "any" ──► AT LEAST ONE header must match)
```

---

## 📌 12.3 Setting Up RabbitMQ in Docker Compose

```yaml
services:
  rabbitmq:
    image: rabbitmq:3.13-management # "-management" includes Web UI!
    container_name: rabbitmq
    ports:
      - "5672:5672"   # AMQP Client Port (for C# microservices)
      - "15672:15672" # Web Management Console (http://localhost:15672)
    environment:
      RABBITMQ_DEFAULT_USER: user
      RABBITMQ_DEFAULT_PASS: password
    networks:
      - ecommerce-network
```

---

## 📌 12.4 Creating the Publisher (Products Microservice)

### 📦 NuGet Package
Install **`RabbitMQ.Client`** (v6.8.1) in both Producer and Consumer microservices.

### 🎬 Connection vs Channel (`IModel`)
```
┌────────────────────────────────────────────────────────┐
│ 🔌 TCP Connection (IConnection) — Heavyweight (1 per app)│
│   └── 🛤️ Channel / Model (IModel) — Lightweight virtual │
│          connection inside TCP used to publish/consume │
└────────────────────────────────────────────────────────┘
```

### 📝 `RabbitMQPublisher.cs` Implementation

```csharp
public class RabbitMQPublisher : IRabbitMQPublisher, IDisposable
{
    private readonly IConfiguration _configuration;
    private readonly IConnection _connection;
    private readonly IModel _channel;

    public RabbitMQPublisher(IConfiguration configuration)
    {
        _configuration = configuration;

        // 1️⃣ Create ConnectionFactory from Environment Variables
        var factory = new ConnectionFactory()
        {
            HostName = _configuration["RabbitMQ_HostName"]!,
            UserName = _configuration["RabbitMQ_UserName"]!,
            Password = _configuration["RabbitMQ_Password"]!,
            Port = Convert.ToInt32(_configuration["RabbitMQ_Port"])
        };

        // 2️⃣ Open TCP Connection and Virtual Channel
        _connection = factory.CreateConnection();
        _channel = _connection.CreateModel();
    }

    public void Publish<T>(string routingKey, T message)
    {
        // 3️⃣ Serialize message object → JSON string → UTF-8 byte[]
        string messageJson = JsonSerializer.Serialize(message);
        byte[] messageBodyInBytes = Encoding.UTF8.GetBytes(messageJson);

        // 4️⃣ Declare Exchange (idempotent: creates if not exists)
        string exchangeName = _configuration["RabbitMQ_Products_Exchange"]!;
        _channel.ExchangeDeclare(
            exchange: exchangeName,
            type: ExchangeType.Direct,
            durable: true); // Survives RabbitMQ server restarts

        // 5️⃣ Publish message to Exchange!
        _channel.BasicPublish(
            exchange: exchangeName,
            routingKey: routingKey,
            basicProperties: null,
            body: messageBodyInBytes);
    }

    public void Dispose()
    {
        _channel.Dispose();
        _connection.Dispose();
    }
}
```

### 📝 Triggering `Publish` When Product Name Changes

```csharp
// ProductsService.cs (inside UpdateProduct)
bool isProductNameChanged = productUpdateRequest.ProductName != existingProduct.ProductName;

// ... update product in MySQL ...

if (isProductNameChanged)
{
    string routingKey = "product.update.name";
    var message = new ProductNameUpdateMessage(product.ProductID, product.ProductName);
    _rabbitMQPublisher.Publish<ProductNameUpdateMessage>(routingKey, message);
}
```

---

## 📌 12.5 Creating the Consumer & Hosted Service (Orders Microservice)

### 🎬 Why Do We Need `IHostedService`?
HTTP Controllers only wake up when an HTTP request arrives. A RabbitMQ Consumer needs to listen **24/7 in the background** from the moment the Orders Service starts until it shuts down! That's what **`IHostedService`** does.

```mermaid
sequenceDiagram
    participant App as Orders Service Startup
    participant HS as RabbitMQHostedService
    participant Cons as RabbitMQConsumer
    participant RMQ as RabbitMQ Broker
    participant Redis as Redis Cache

    App->>HS: StartAsync() on boot
    HS->>Cons: Consume()
    Cons->>RMQ: ExchangeDeclare + QueueDeclare + QueueBind
    RMQ-->>Cons: 'Received' Event fires when message arrives!
    Cons->>Redis: RemoveAsync("product:{id}") (Invalidate stale cache!)
```

### 📝 `RabbitMQProductNameUpdateConsumer.cs`

```csharp
public class RabbitMQProductNameUpdateConsumer : IDisposable
{
    // ... _connection, _channel, _distributedCache injected ...

    public void Consume()
    {
        string routingKey = "product.update.name";
        string queueName = "orders.product.update.name.queue";
        string exchangeName = _configuration["RabbitMQ_Products_Exchange"]!;

        // 1️⃣ Ensure Exchange exists
        _channel.ExchangeDeclare(exchange: exchangeName, type: ExchangeType.Direct, durable: true);

        // 2️⃣ Declare Queue (durable: true, exclusive: false, autoDelete: false)
        _channel.QueueDeclare(queue: queueName, durable: true, exclusive: false, autoDelete: false);

        // 3️⃣ Bind Queue to Exchange with BindingKey (routingKey)
        _channel.QueueBind(queue: queueName, exchange: exchangeName, routingKey: routingKey);

        // 4️⃣ Set up EventingBasicConsumer listener
        var consumer = new EventingBasicConsumer(_channel);
        consumer.Received += async (sender, args) =>
        {
            byte[] body = args.Body.ToArray();
            string messageJson = Encoding.UTF8.GetString(body);

            var message = JsonSerializer.Deserialize<ProductNameUpdateMessage>(messageJson);
            if (message != null)
            {
                // 5️⃣ Invalidate / Update Redis Cache!
                string cacheKey = $"product:{message.ProductID}";
                await _distributedCache.RemoveAsync(cacheKey);
            }
        };

        // 6️⃣ Start consuming messages! (autoAck: true removes message from queue)
        _channel.BasicConsume(queue: queueName, autoAck: true, consumer: consumer);
    }
}
```

### 📝 `RabbitMQProductNameUpdateHostedService.cs`

```csharp
public class RabbitMQProductNameUpdateHostedService : IHostedService
{
    private readonly IRabbitMQProductNameUpdateConsumer _consumer;

    public Task StartAsync(CancellationToken cancellationToken)
    {
        _consumer.Consume(); // Starts listening on app startup!
        return Task.CompletedTask;
    }

    public Task StopAsync(CancellationToken cancellationToken)
    {
        _consumer.Dispose(); // Disposes channel & connection on shutdown
        return Task.CompletedTask;
    }
}

// Register in DependencyInjection.cs:
services.AddHostedService<RabbitMQProductNameUpdateHostedService>();
```

### 📝 Key Takeaways
- [ ] **RabbitMQ** decouples microservices via asynchronous event-driven messaging (AMQP protocol, port `5672`, management UI `15672`)
- [ ] **Exchanges** route messages to **Queues** based on **Bindings** (`Direct`, `Fanout`, `Topic`, `Headers`)
- [ ] Publishers declare the **Exchange** and call `BasicPublish`; Consumers declare the **Queue**, bind it with `QueueBind`, and listen via `EventingBasicConsumer`
- [ ] Use **`IHostedService`** so your consumer runs continuously in the background
- [ ] Combine RabbitMQ with **Redis Cache Invalidation**: when Products Service updates/deletes a product, publish an event so Orders Service immediately evicts the stale cache key!

> 🚀 **Next:** Taking our microservices to the Cloud! **Azure, Containers, and Kubernetes (AKS)**!
