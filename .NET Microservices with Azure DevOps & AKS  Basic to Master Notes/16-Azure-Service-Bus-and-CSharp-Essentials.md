# 🚌 Section 16 & 17: Azure Service Bus, DevOps Self-Hosted Agents & C# Essentials

> **Course Transcript Coverage:** Lines `66375` – `75725`  
> **Goal:** Migrate asynchronous event-driven messaging to **Azure Service Bus** (Topics, Subscriptions, Dead Letter Queues, SQL Filters, Cross-Entity Transactions), handle **RabbitMQ startup resilience & v7 upgrade**, configure **Self-Hosted Azure DevOps Agents**, and master the **C# Essentials** used throughout our microservices.

---

## 🗺️ Part 1: Azure Service Bus Architecture

### 1.1 Why Azure Service Bus vs RabbitMQ?
While **RabbitMQ** can run inside a Docker container or Kubernetes pod, managing its high availability, persistent storage volumes, clustering, and security patches in production takes operational effort. **Azure Service Bus** is a **fully managed enterprise message broker (PaaS)** hosted in Azure.

| Feature | 🐇 RabbitMQ (Self-Hosted / Container) | 🚌 Azure Service Bus (Managed PaaS) |
| :--- | :--- | :--- |
| **Hosting Model** | Container / VM (You manage uptime & storage) | Fully Managed by Azure (99.9%+ SLA) |
| **Routing Mechanism** | Producer → **Exchange** → Binding → **Queue** | Producer → **Queue** OR **Topic** → **Subscriptions** |
| **1-to-1 Messaging** | Direct Exchange / Single Queue | **Service Bus Queue** |
| **1-to-Many (Pub/Sub)** | Fanout / Topic / Headers Exchange | **Service Bus Topic** + **Subscriptions** (with SQL/Correlation Filters) |
| **Poison Messages** | Manual Dead-Letter Exchange (`x-dead-letter-exchange`) | Built-in automatic **Dead-Letter Queue (`$DeadLetterQueue`)** after 10 failed deliveries |
| **.NET NuGet Package** | `RabbitMQ.Client` | `Azure.Messaging.ServiceBus` |

---

### 1.2 Queues vs Topics & Subscriptions (Animated Flow)

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    1. SERVICE BUS QUEUE (Point-to-Point)                │
│                                                                         │
│   [Producer] ───(SendMessageAsync)───► [ Queue ] ───► [Single Consumer] │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│             2. SERVICE BUS TOPIC & SUBSCRIPTIONS (Pub / Sub)            │
│                                                                         │
│                                       ┌──► [Sub: products.updates.orders] ──► [Orders MS]
│   [Products MS] ──► [Topic:           │    (Filter: 1=1 / All Messages)
│    (Publisher)       products.updates]├──► [Sub: products.updates.search] ──► [Search MS]
│                                       │    (Filter: Category = 'Electronics')
│                                       └──► [Sub: products.updates.audit]  ──► [Audit MS]
└─────────────────────────────────────────────────────────────────────────┘
```

```mermaid
flowchart LR
    subgraph AzureServiceBus["🚌 Azure Service Bus Namespace (ecommerce-sb-namespace)"]
        T1["📢 Topic: products.updates"]
        T2["📢 Topic: products.deletions"]
        T3["📢 Topic: orders.placed"]
        
        S1["📬 Subscription:\nproducts.updates.orders"]
        S2["📬 Subscription:\nproducts.deletions.orders"]
        S3["📬 Subscription:\norders.placed.products"]
        DLQ["💀 $DeadLetterQueue\n(After 10 failed retries)"]
        
        T1 -->|"Copy of msg"| S1
        T2 -->|"Copy of msg"| S2
        T3 -->|"SQL Filter:\nOrderItemsCount = 1"| S3
        S1 -.->|"MaxDeliveryCount (10) exceeded"| DLQ
    end

    ProdMS["📦 Products Microservice"] -->|"Publish update/delete"| T1 & T2
    S1 & S2 -->|"ServiceBusProcessor"| OrdMS["🛒 Orders Microservice"]
    OrdMS -->|"Publish order placed"| T3
    S3 -->|"Reduce Stock Quantity"| ProdMS
```

> [!TIP]
> **🔰 Beginner Tip — Topics vs Subscriptions:**
> Think of a **Topic** as a YouTube channel and a **Subscription** as an individual subscriber's inbox.
> - You **cannot** read messages directly from a Topic! Even in the Azure Portal's *Service Bus Explorer (Peek Mode)*, you must create at least one **Subscription** first.
> - Any message published to a Topic *before* a Subscription was created is **not** retroactively delivered to that new Subscription.

---

## 🛠️ Part 2: Provisioning Azure Service Bus via Azure CLI

```bash
# 1. Create the Service Bus Namespace (Standard or Premium tier required for Topics!)
az servicebus namespace create \
  --resource-group ecommerce-resource-group \
  --name ecommerce-servicebus-namespace \
  --location centralindia \
  --sku Standard

# 2. Create Topics (1 GB max size, 14 days Time-To-Live)
az servicebus topic create \
  --resource-group ecommerce-resource-group \
  --namespace-name ecommerce-servicebus-namespace \
  --name products.updates \
  --max-size 1024 \
  --default-message-time-to-live P14D

az servicebus topic create \
  --resource-group ecommerce-resource-group \
  --namespace-name ecommerce-servicebus-namespace \
  --name products.deletions \
  --max-size 1024 \
  --default-message-time-to-live P14D

az servicebus topic create \
  --resource-group ecommerce-resource-group \
  --namespace-name ecommerce-servicebus-namespace \
  --name orders.placed \
  --max-size 1024 \
  --default-message-time-to-live P14D

# 3. Create Subscriptions under each Topic
az servicebus topic subscription create \
  --resource-group ecommerce-resource-group \
  --namespace-name ecommerce-servicebus-namespace \
  --topic-name products.updates \
  --name products.updates.orders

az servicebus topic subscription create \
  --resource-group ecommerce-resource-group \
  --namespace-name ecommerce-servicebus-namespace \
  --topic-name products.deletions \
  --name products.deletions.orders

az servicebus topic subscription create \
  --resource-group ecommerce-resource-group \
  --namespace-name ecommerce-servicebus-namespace \
  --topic-name orders.placed \
  --name orders.placed.products
```

> [!WARNING]
> **⚠️ Common Mistake — Basic SKU Tier:**
> The **Basic** SKU tier in Azure Service Bus only supports **Queues**. To use **Topics and Subscriptions**, you **must** choose **Standard** or **Premium** tier (`--sku Standard`).

---

## 💻 Part 3: Implementing Publisher & Subscriber in .NET 8 (`Azure.Messaging.ServiceBus`)

### 3.1 Configuration (`appsettings.json`) & DI Registration

```json
{
  "ServiceBus": {
    "eCommerceServiceBusNamespace": "Endpoint=sb://ecommerce-servicebus-namespace.servicebus.windows.net/;SharedAccessKeyName=RootManageSharedAccessKey;SharedAccessKey=YOUR_KEY",
    "ServiceBusProductsUpdatesTopic": "products.updates",
    "ServiceBusProductsUpdatesOrdersSubscription": "products.updates.orders",
    "ServiceBusProductsDeletionsTopic": "products.deletions",
    "ServiceBusProductsDeletionsOrdersSubscription": "products.deletions.orders",
    "ServiceBusOrdersPlacedTopic": "orders.placed",
    "ServiceBusOrdersPlacedProductsSubscription": "orders.placed.products"
  }
}
```

Register `ServiceBusClient` as a **Singleton** in `DependencyInjection.cs`:

```csharp
using Azure.Messaging.ServiceBus;

services.AddSingleton<ServiceBusClient>( provider =>
{
    string connectionString = configuration["ServiceBus:eCommerceServiceBusNamespace"]!;
    return new ServiceBusClient(connectionString);
});
services.AddSingleton<IServiceBusPublisher, ServiceBusPublisher>();
```

---

### 3.2 Publisher Implementation (`ServiceBusPublisher.cs`)

Notice how we pass the `topicConfigName` dynamically so the same `ServiceBusPublisher` can publish to `products.updates`, `products.deletions`, or `orders.placed`!

```csharp
using System.Text.Json;
using Azure.Messaging.ServiceBus;
using Microsoft.Extensions.Configuration;

namespace eCommerce.ProductsMicroservice.BusinessLogicLayer.ServiceBus;

public interface IServiceBusPublisher
{
    Task Publish<T>(string topicConfigName, Dictionary<string, object> headers, T message);
}

public class ServiceBusPublisher : IServiceBusPublisher
{
    private readonly ServiceBusClient _serviceBusClient;
    private readonly IConfiguration _configuration;

    public ServiceBusPublisher(ServiceBusClient serviceBusClient, IConfiguration configuration)
    {
        _serviceBusClient = serviceBusClient;
        _configuration = configuration;
    }

    public async Task Publish<T>(string topicConfigName, Dictionary<string, object> headers, T message)
    {
        // 1. Resolve actual topic name from configuration (e.g. "products.updates")
        string topicName = _configuration[$"ServiceBus:{topicConfigName}"]!;

        // 2. Create a ServiceBusSender for the target Topic
        ServiceBusSender sender = _serviceBusClient.CreateSender(topicName);

        // 3. Serialize the payload to JSON and wrap in ServiceBusMessage
        string messageJson = JsonSerializer.Serialize(message);
        ServiceBusMessage serviceBusMessage = new ServiceBusMessage(messageJson);

        // 4. Copy custom headers into ApplicationProperties one-by-one
        // (Do NOT overwrite ApplicationProperties directly so built-in properties stay intact!)
        foreach (KeyValuePair<string, object> header in headers)
        {
            serviceBusMessage.ApplicationProperties[header.Key] = header.Value;
        }

        // 5. Send message asynchronously
        await sender.SendMessageAsync(serviceBusMessage);
    }
}
```

---

### 3.3 Subscriber Implementation (`ServiceBusProductUpdateConsumer.cs` & Hosted Service)

How does a microservice continuously listen for incoming Service Bus messages in the background?
1. Create a **`ServiceBusProcessor`** using `_serviceBusClient.CreateProcessor(topicName, subscriptionName, options)`.
2. Set **`AutoCompleteMessages = false`** so messages are only removed from the subscription when our code explicitly calls `args.CompleteMessageAsync(args.Message)` after updating Redis/DB without errors.
3. Subscribe to **`ProcessMessageAsync`** and **`ProcessErrorAsync`** events, and start listening inside an **`IHostedService`**.

```csharp
using System.Text.Json;
using Azure.Messaging.ServiceBus;
using Microsoft.Extensions.Caching.Distributed;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.Logging;

namespace eCommerce.OrdersMicroservice.BusinessLogicLayer.ServiceBus;

public class ServiceBusProductUpdateConsumer : IServiceBusProductUpdateConsumer, IDisposable
{
    private readonly ServiceBusClient _serviceBusClient;
    private readonly ServiceBusProcessor _processor;
    private readonly IDistributedCache _distributedCache;
    private readonly ILogger<ServiceBusProductUpdateConsumer> _logger;

    public ServiceBusProductUpdateConsumer(
        ServiceBusClient serviceBusClient,
        IDistributedCache distributedCache,
        ILogger<ServiceBusProductUpdateConsumer> logger,
        IConfiguration configuration)
    {
        _serviceBusClient = serviceBusClient;
        _distributedCache = distributedCache;
        _logger = logger;

        string topicName = configuration["ServiceBus:ServiceBusProductsUpdatesTopic"]!;
        string subscriptionName = configuration["ServiceBus:ServiceBusProductsUpdatesOrdersSubscription"]!;

        // Disable AutoCompleteMessages for durability (manual acknowledgement)
        _processor = _serviceBusClient.CreateProcessor(
            topicName,
            subscriptionName,
            new ServiceBusProcessorOptions { AutoCompleteMessages = false }
        );

        // Subscribe to message & error events
        _processor.ProcessMessageAsync += Processor_ProcessMessageAsync;
        _processor.ProcessErrorAsync += Processor_ProcessErrorAsync;
    }

    private async Task Processor_ProcessMessageAsync(ProcessMessageEventArgs args)
    {
        string bodyJson = args.Message.Body.ToString();
        ProductDTO? product = JsonSerializer.Deserialize<ProductDTO>(bodyJson);

        if (product != null)
        {
            // Update Redis Cache with the updated product
            string cacheKey = $"product:{product.ProductID}";
            await _distributedCache.SetStringAsync(cacheKey, bodyJson);
            _logger.LogInformation("Updated Redis cache via Service Bus for ProductID: {ProductID}", product.ProductID);
        }

        // Manually acknowledge message completion so it is deleted from Subscription!
        await args.CompleteMessageAsync(args.Message);
    }

    private Task Processor_ProcessErrorAsync(ProcessErrorEventArgs args)
    {
        _logger.LogError(args.Exception, "ServiceBus Error in {ErrorSource}", args.ErrorSource);
        return Task.CompletedTask;
    }

    public async Task ConsumeAsync()
    {
        await _processor.StartProcessingAsync();
    }

    public async void Dispose()
    {
        await _processor.DisposeAsync();
        await _serviceBusClient.DisposeAsync();
    }
}
```

> [!IMPORTANT]
> **⚠️ Common Mistake — Enum vs String Serialization in Redis Cache:**
> When `ProductsMicroservice` published `ProductResponse` (where `Category` was an `enum` `CategoryOptions`), `JsonSerializer.Serialize` wrote `"Category": 0` (numeric integer) into the Service Bus message and Redis cache. Later, when `OrdersMicroservice` tried to deserialize the cached JSON into `ProductDTO` (where `Category` is `string`), it threw a `JsonException: The JSON value could not be converted to System.String`!
> **Fix:** Ensure both producer and consumer use a consistent contract (`ProductDTO` with `string? Category`) so cached JSON format matches across RabbitMQ, Service Bus, and HTTP calls.

---

## 💀 Part 4: Dead Letter Queues (DLQ), Filters & Transactions

### 4.1 Dead Letter Queue (`$DeadLetterQueue`)
What happens when `AutoCompleteMessages = false` and your `ProcessMessageAsync` handler throws an unhandled exception?
1. The message lock expires and the message returns to the subscription to be retried.
2. Each retry increments the message's `DeliveryCount`.
3. Once **`DeliveryCount` reaches 10** (the default `MaxDeliveryCount`), Azure Service Bus automatically moves the poison message out of the main subscription into its **Dead Letter Queue (DLQ)** so it stops blocking healthy messages!

```
[Topic: products.updates]
          │
          ▼
[Subscription: products.updates.orders] ◄─── Retry #1..#10 (Exception thrown!)
          │
          │ (After 10 failed deliveries: MaxDeliveryCountExceeded)
          ▼
[DLQ Path: products.updates/Subscriptions/products.updates.orders/$DeadLetterQueue]
```

#### Reading & Completing Messages from the DLQ Programmatically:
```csharp
string topicName = "products.updates";
string subscriptionName = "products.updates.orders";

// Exact Microsoft-defined path for a Subscription's Dead Letter Queue:
string dlqPath = $"{topicName}/Subscriptions/{subscriptionName}/$DeadLetterQueue";

await using var client = new ServiceBusClient(connectionString);
await using var processor = client.CreateProcessor(dlqPath, new ServiceBusProcessorOptions
{
    AutoCompleteMessages = false
});

processor.ProcessMessageAsync += async (ProcessMessageEventArgs args) =>
{
    ServiceBusReceivedMessage msg = args.Message;
    Console.WriteLine($"Body: {msg.Body}");
    Console.WriteLine($"MessageId: {msg.MessageId}, SequenceNumber: {msg.SequenceNumber}");
    Console.WriteLine($"DeadLetterReason: {msg.DeadLetterReason}");
    Console.WriteLine($"DeadLetterErrorDescription: {msg.DeadLetterErrorDescription}");

    foreach (var prop in msg.ApplicationProperties)
    {
        Console.WriteLine($"Header {prop.Key}: {prop.Value}");
    }

    // Acknowledge so it is permanently removed from the DLQ
    await args.CompleteMessageAsync(msg);
};
```

---

### 4.2 Service Bus Subscription Filters (SQL Filters & Correlation Filters)
By default, every new subscription has a rule named **`$Default`** with the SQL condition **`1=1`** (which matches **all** messages sent to the topic).
- If you want a subscription to only receive specific messages (e.g., `OrderItemsCount = 1`), you must:
  1. **Delete the `$Default` rule first** (because multiple filters on the same subscription act as `OR`, so keeping `$Default` (`1=1`) would still allow every message through!).
  2. **Create a custom SQL Filter rule** (or **Correlation Filter** for matching system + application properties with `AND`).

```bash
# 1. Delete the default $Default (1=1) filter rule
az servicebus topic subscription rule delete \
  --resource-group ecommerce-resource-group \
  --namespace-name ecommerce-servicebus-namespace \
  --topic-name orders.placed \
  --subscription-name orders.placed.products \
  --name '$Default'

# 2. Create a custom SQL Filter rule checking ApplicationProperties['OrderItemsCount']
az servicebus topic subscription rule create \
  --resource-group ecommerce-resource-group \
  --namespace-name ecommerce-servicebus-namespace \
  --topic-name orders.placed \
  --subscription-name orders.placed.products \
  --name OrderItemsCountRule \
  --filter-sql-expression "OrderItemsCount = 1"
```

---

### 4.3 Service Bus Cross-Entity Transactions (`TransactionScope`)
Suppose you want to **read a failed message from a Dead Letter Queue** AND **re-publish it to a reprocessing topic (`orders.placed.reprocess`)** atomically. If sending to the new topic fails, the message must **not** be removed from the DLQ!

```csharp
using System.Transactions;
using Azure.Messaging.ServiceBus;

// 1. Enable Cross-Entity Transactions on ServiceBusClientOptions!
var client = new ServiceBusClient(connectionString, new ServiceBusClientOptions
{
    EnableCrossEntityTransactions = true
});

// 2. Wrap Receive + Send + Complete inside an async TransactionScope
using (var ts = new TransactionScope(TransactionScopeAsyncFlowOption.Enabled))
{
    try
    {
        ServiceBusSender sender = client.CreateSender("orders.placed.reprocess");

        var forwardedMessage = new ServiceBusMessage(args.Message.Body)
        {
            MessageId = args.Message.MessageId
        };
        foreach (var prop in args.Message.ApplicationProperties)
        {
            forwardedMessage.ApplicationProperties[prop.Key] = prop.Value;
        }

        // Operation A: Send to reprocess topic
        await sender.SendMessageAsync(forwardedMessage);

        // Operation B: Complete (remove) from Dead Letter Queue
        await args.CompleteMessageAsync(args.Message);

        // Commit both operations atomically!
        ts.Complete();
    }
    catch (Exception ex)
    {
        // If ts.Complete() is not reached, TransactionScope automatically rolls back both!
        Console.WriteLine($"Transaction rolled back: {ex.Message}");
    }
}
```

---

## 🐇 Part 5: RabbitMQ Startup Resilience & `RabbitMQ.Client` v7 Upgrade

### 5.1 Fixing RabbitMQ `BrokerUnreachableException` on Container Startup
When running `docker-compose up`, the `orders-microservice` container often starts faster than the `rabbitmq` container, causing `_connectionFactory.CreateConnection()` in the constructor to crash with `BrokerUnreachableException`.

**Solution:** Move connection creation out of the constructor into an `Initialize(int delay = 3000)` retry loop called by the `IHostedService`:

```csharp
public async Task Initialize(int delay = 3000)
{
    bool connected = false;
    int attemptCount = 0;

    while (!connected)
    {
        try
        {
            await SetupConnectionAndChannel();
            connected = true;
            _logger.LogInformation("RabbitMQ connection established successfully.");
        }
        catch (Exception ex)
        {
            attemptCount++;
            _logger.LogWarning(ex, "RabbitMQ connection attempt {Attempt} failed. Retrying in {Delay}ms...", attemptCount, delay);
            await Task.Delay(delay);
        }
    }
}
```

---

### 5.2 Upgrading `RabbitMQ.Client` from v6 to v7 (Breaking Changes Cheat Sheet)
`RabbitMQ.Client` v7.0 converted all synchronous channel/model APIs into **asynchronous (`Async`)** APIs and renamed `IModel` to `IChannel`:

| Concept | `RabbitMQ.Client` v6 (Synchronous) | `RabbitMQ.Client` v7 (Asynchronous) |
| :--- | :--- | :--- |
| **Channel Interface** | `IModel _channel;` | `IChannel _channel;` |
| **Create Connection** | `factory.CreateConnection()` | `await factory.CreateConnectionAsync()` |
| **Create Channel** | `_connection.CreateModel()` | `await _connection.CreateChannelAsync()` |
| **Declare Exchange** | `_channel.ExchangeDeclare(...)` | `await _channel.ExchangeDeclareAsync(...)` |
| **Declare Queue** | `_channel.QueueDeclare(...)` | `await _channel.QueueDeclareAsync(...)` |
| **Bind Queue** | `_channel.QueueBind(...)` | `await _channel.QueueBindAsync(...)` |
| **Basic Properties** | `_channel.CreateBasicProperties()` | `new BasicProperties()` |
| **Publish Message** | `_channel.BasicPublish(exchange, routingKey, props, body)` | `await _channel.BasicPublishAsync(exchange, routingKey, mandatory: true, props, body)` |
| **Consumer Class** | `new EventingBasicConsumer(_channel)` (`consumer.Received += ...`) | `new AsyncEventingBasicConsumer(_channel)` (`consumer.ReceivedAsync += ...`) |
| **Start Consuming** | `_channel.BasicConsume(...)` | `await _channel.BasicConsumeAsync(...)` |

---

## 🖥️ Part 6: Self-Hosted Agents in Azure DevOps & Clearing Cloud Resources

### 6.1 Why Self-Hosted Agents?
New Azure DevOps organizations sometimes wait 2–3 business days for Microsoft to approve free Microsoft-hosted parallelism. You can bypass this wait immediately by running **Self-Hosted Agents** on your own machine:
1. Create two Self-Hosted Agent Pools in **Organization Settings → Agent pools**:
   - `Windows` (runs NuGet restore & `VSTest` unit test jobs on PowerShell via `config.cmd` and `run.cmd`)
   - `Linux` (runs inside **WSL2 Ubuntu** with Docker installed via `config.sh` and `run.sh` to build/push Linux Docker images and deploy to AKS)
2. Authenticate both agents using a **Personal Access Token (PAT)**.
3. Reference the pool in your pipeline YAML:
   ```yaml
   pool:
     name: Linux # or Windows for test job
   ```

### 6.2 Clearing Azure Resources (Preventing Unexpected Cloud Bills)
Once you finish practicing:
1. Go to **Azure Portal → Resource Groups → `ecommerce-resource-group` → Delete resource group**. Since AKS, ACR, APIM, Key Vault, and Service Bus were all created inside this single resource group, deleting it deletes every billable resource at once!
2. Optionally navigate to **Subscriptions → Free Trial → Cancel subscription** when completely done.

---

## 🧱 Part 7: C# Essentials for Microservices (Quick Reference)

Lines `73704` – `75725` of the course provide a beginner refresher on the 8 core C# features used heavily across our microservices:

### 7.1 Extension Methods (`this` Keyword)
Allows you to inject new instance-like methods into an existing class or interface (such as `IServiceCollection` or `IApplicationBuilder`) **without modifying its source code**.
- **Rules:** Must be declared in a **top-level `static class`**, as a **`static` method**, where the first parameter is prefixed with **`this`**.
```csharp
public static class DependencyInjectionExtensions
{
    // Used in Program.cs as: builder.Services.AddBusinessLogicLayer();
    public static IServiceCollection AddBusinessLogicLayer(this IServiceCollection services)
    {
        services.AddScoped<IProductsService, ProductsService>();
        return services;
    }
}
```

### 7.2 Anonymous Methods vs Lambda Expressions (`=>`)
Both create nameless inline methods that can be assigned to delegates or events (like RabbitMQ's `ReceivedAsync` or Service Bus's `ProcessMessageAsync`):
```csharp
// 1. Anonymous Method (C# 2.0 - uses 'delegate' keyword)
myEvent += delegate(int a, int b) { return a + b; };

// 2. Lambda Expression (C# 3.0+ - uses '=>' arrow operator & inferred parameter types)
myEvent += (a, b) => a + b;
```

### 7.3 `Dictionary<TKey, TValue>` vs `List<T>`
- **`List<T>`** is **index-based** (`0, 1, 2...`) for ordered sequences.
- **`Dictionary<TKey, TValue>`** is **key-based** (e.g., employee ID → employee name, or message header name → header value).
- **Rules:** Keys **cannot be `null` or duplicate** (`ArgumentException` on duplicate key); values can be `null` or duplicate. Use `.ContainsKey(key)`, `.Remove(key)`, or iterate via `foreach (KeyValuePair<TKey, TValue> item in dict)`.

### 7.4 Interfaces (`IContract`) vs Abstract Classes
| Feature | `interface` (e.g., `IProductsRepository`) | `abstract class` |
| :--- | :--- | :--- |
| **Purpose** | Pure contract of methods/properties/events | Partial implementation + abstract members |
| **Fields & Constructors** | ❌ Not allowed | ✅ Allowed |
| **Multiple Inheritance** | ✅ A class can implement **multiple** interfaces | ❌ A class can inherit only **one** base class |
| **Microservices Usage** | Used everywhere for **Dependency Injection & Moq Unit Testing** | Used for shared base entities or base controllers |

### 7.5 C# 9+ Top-Level Statements (`Program.cs`)
- Allows writing executable startup code directly at the top of `Program.cs` without boilerplate `namespace`, `class Program`, and `static void Main(string[] args)`.
- **Rules:**
  1. Only **one file per project** can contain top-level statements (`CS8802`).
  2. Top-level statements **must precede** any namespace or type/class declarations in that file (`CS8803`).
  3. The compiler automatically generates an `async Main(string[] args)` method behind the scenes.

### 7.6 C# 9+ Nullable Reference Types (`Employee` vs `Employee?`)
Prevents runtime `NullReferenceException` ("the billion-dollar mistake") by moving null checks to **compile-time warnings**:
- **`Employee emp`** (Non-nullable reference type): Compiler warns (`CS8600` / `CS8603`) if you try to assign or return `null`.
- **`Employee? emp`** (Nullable reference type): Explicitly allows `null`, and the compiler warns (`CS8602: Dereference of a possibly null reference`) if you access `emp.Name` without an `if (emp != null)` check first!

### 7.7 C# 9+ `record` Types (Immutable DTOs)
In our microservices, almost all DTOs (`ProductDTO`, `OrderResponse`, `UserDTO`) are defined as **`record`** types!
```csharp
// Single-line positional record:
public record ProductDTO(Guid ProductID, string ProductName, string? Category, double UnitPrice, int QuantityInStock);
```
What the compiler generates automatically for a `record`:
1. **`init`-only properties** (`{ get; init; }`) — **immutable by default** once constructed!
2. **Parameterized constructor** matching the positional arguments + deconstructor.
3. **Value-based equality** (two `ProductDTO` instances with identical property values are `==` equal, unlike classes which compare memory references, making `record` ideal for xUnit `Assert.Equal` assertions!).
4. Non-destructive mutation via **`with` expressions** (`var updated = product with { UnitPrice = 25.0 };`).

---

## 📝 Key Takeaways Checklist

- [x] **Azure Service Bus Topics & Subscriptions** provide enterprise cloud Pub/Sub messaging; always use **Standard** or **Premium** SKU for Topics.
- [x] Use **`AutoCompleteMessages = false`** on `ServiceBusProcessorOptions` and call `await args.CompleteMessageAsync(args.Message)` only after business logic succeeds.
- [x] Messages failing 10 times (`MaxDeliveryCount`) automatically move to **`<topic>/Subscriptions/<subName>/$DeadLetterQueue`**.
- [x] Delete the **`$Default` (`1=1`)** rule before adding custom **SQL Filters** to a Service Bus Subscription.
- [x] Enable **`EnableCrossEntityTransactions = true`** and wrap `SendMessageAsync` + `CompleteMessageAsync` in a **`TransactionScope(TransactionScopeAsyncFlowOption.Enabled)`** for atomic cross-entity workflows.
- [x] **`RabbitMQ.Client` v7** replaces `IModel` with `IChannel` and makes all operations `Async`.
- [x] **Extension Methods**, **Lambdas**, **Dictionaries**, **Interfaces**, **Top-Level Statements**, **Nullable Reference Types (`?`)**, and **Immutable `record` DTOs** form the core C# building blocks of modern .NET 8 microservices.
