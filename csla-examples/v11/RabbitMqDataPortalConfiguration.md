# RabbitMQ Data Portal Channel: Queue Types and URIs (CSLA 11)

This document applies to CSLA 11 (`Csla.Channels.RabbitMq` 11.x, which references `RabbitMQ.Client` 7.3). It covers what changed for the RabbitMQ data portal channel: durable queues and `RabbitMqQueueType`, RabbitMQ 4 support, URI ports and credentials, and starting the server. For general setup (server host, client proxy, message flow) see `RabbitMqDataPortalConfiguration.md`.

## Summary for code generation

* The server's data portal queue and a **named** reply queue (`?reply=name`) are declared as **durable classic queues** by default. This works with RabbitMQ 3.x and 4.x. Messages are still sent non-persistent.
* Choose the queue type with `RabbitMqPortalOptions.QueueType` (server) and `RabbitMqProxyOptions.ReplyQueueType` (client, named reply queue only). Values: `RabbitMqQueueType.Durable` (default), `Quorum`, `Transient`.
* The default reply queue (no `?reply=`) is server-named and exclusive; `ReplyQueueType` doesn't apply to it.
* Every server listening on the same queue must use the same queue type.
* `await portal.StartListening()`. It returns once the queue is declared and the consumer is running, and throws if the connection or the queue declaration fails. Don't discard the task with `_ =`.
* A port in the URI (`rabbitmq://host:5673/queue`) is used. The user name and password in the URI are percent-decoded: encode `@` as `%40`, `:` as `%3A`, `/` as `%2F`, and a literal `%` as `%25`.
* The channel is async only: synchronous data portal calls throw `NotSupportedException`.

## Server

```csharp
using Csla.Channels.RabbitMq;
using Csla.Configuration;
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddCsla(o => o
    .DataPortal(o => o
        .AddServerSideDataPortal(o => o
            .UseRabbitMqPortal(o =>
            {
                o.DataPortalUri = new Uri("rabbitmq://localhost:5672/dataportal");
                o.QueueType = RabbitMqQueueType.Durable;   // default; Quorum for a replicated cluster queue
            }))));
var serviceProvider = services.BuildServiceProvider();

var factory = serviceProvider.GetRequiredService<IRabbitMqPortalFactory>();
using var portal = factory.CreateRabbitMqPortal();

// Declares the queue and starts the consumer; awaited so startup failures are reported.
// Messages are then processed in the background until the portal is disposed.
await portal.StartListening();
Console.WriteLine("Listening. Press any key to exit");
Console.ReadKey();
```

```csharp
// Wrong: a failure to connect or to declare the queue (PRECONDITION_FAILED) is lost,
// and clients just time out
_ = portal.StartListening();

// Right
await portal.StartListening();
```

## Client

```csharp
services.AddCsla(o => o
    .DataPortal(o => o
        .AddClientSideDataPortal(o => o
            .UseRabbitMqProxy(o =>
            {
                o.DataPortalUrl = "rabbitmq://localhost:5672/dataportal?reply=client1";
                o.ReplyQueueType = RabbitMqQueueType.Durable;   // only used with ?reply=
                o.Timeout = TimeSpan.FromSeconds(30);           // default 30 seconds
            }))));
```

Without `?reply=`, the client uses a server-named exclusive reply queue that RabbitMQ deletes when the client disconnects.

## Queue types

| `RabbitMqQueueType` | Declares | Brokers |
|---|---|---|
| `Durable` (default) | Durable classic queue | RabbitMQ 3.x and 4.x |
| `Quorum` | Quorum queue (`x-queue-type: quorum`), durable and replicated across the cluster | RabbitMQ 3.8 and later |
| `Transient` | Non-durable classic queue (the CSLA 10 behavior) | RabbitMQ 3.x, or 4.x only with `deprecated_features.permit.transient_nonexcl_queues = true` |

RabbitMQ 4.0 denies transient non-exclusive queues, so with `Transient` (or with CSLA 10) a RabbitMQ 4 broker refuses the server queue and clients time out.

## Upgrading from CSLA 10: `PRECONDITION_FAILED` (406)

RabbitMQ won't redeclare an existing queue with different settings. If a RabbitMQ 3.x broker still has the transient queue CSLA 10 created, the CSLA 11 server fails in `StartListening` with:

```
PRECONDITION_FAILED - inequivalent arg 'durable' for queue 'dataportal' in vhost '/': received 'true' but current is 'false'  (AMQP 406)
```

Fix it one of these ways:

* Delete the queue once (for example in the management UI, or `rabbitmqctl delete_queue dataportal`). Transient queues are also removed when the broker restarts.
* Keep the old queue: set `QueueType = RabbitMqQueueType.Transient` on every server, and `ReplyQueueType = RabbitMqQueueType.Transient` on clients that use `?reply=name`.

The same error occurs when servers sharing a queue use different `QueueType` values. Use one type for all of them.

## URI

```
rabbitmq://[username:password@]host[:port]/queuename[?reply=replyqueuename]
```

```csharp
// Wrong: the '@' in the password isn't encoded, so the URI is parsed wrongly or rejected
o.DataPortalUrl = "rabbitmq://app:p@ss@rabbit.example.com/dataportal";

// Right: percent-encode reserved characters in the user name and password
o.DataPortalUrl = "rabbitmq://app:p%40ss@rabbit.example.com:5673/dataportal";
```

* The port is used when present; otherwise 5672. (CSLA 10 ignored it and always used 5672.)
* The password is everything after the first `:` in the user info, percent-decoded. A password that contains a literal `%` must be written as `%25`. Passwords that CSLA 10 accepted unencoded but that contain `%` now decode differently; encode them.
* Build the string with `Uri.EscapeDataString(password)` when the password comes from configuration.

## Related

* `RabbitMqDataPortalConfiguration.md` - full channel setup, message flow, troubleshooting
* `DataPortalChannels.md` - all data portal channels
* `UpgradingToCsla11.md` - all CSLA 10 to 11 changes
