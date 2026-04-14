# Nuntius

## Description

Nuntius is the content subscription and notification backend service for the enterprise software platform. The name comes from the Latin word for "messenger" or "herald." It allows users to subscribe to content changes across all platform services and dispatches notifications through pluggable channels -- email, Slack, Teams, Matrix, Discord, webhooks, and digest batches.

The platform is written in Rust and provides a GraphQL API for managing subscriptions. All platform services publish lifecycle events to **NATS JetStream** as their event backbone. Nuntius consumes those events, matches them against user-defined subscriptions (with source, event type, and metadata filters), and dispatches notifications via a plugin system. Notifications can be delivered immediately or batched into hourly, daily, or weekly digests.

Nuntius does not originate events -- it is a pure consumer. The events it processes are published by:

- **Adeptus** -- document created, updated, lifecycle status changed, file uploaded
- **Sparta** -- spare part created, updated, lifecycle changed, media uploaded, compatibility updated
- **Artemis** -- artifact uploaded, lifecycle changed, product created
- **Genesis** -- unit produced, status changed, service event recorded, firmware updated
- **Pactum** -- license version published, consent withdrawn

Nuntius answers two fundamental questions:

1. **What changed that I care about?** (subscription matching)
2. **How and when should I be told?** (dispatch and scheduling)

## Features

### Core Features

- **User-Defined Subscriptions**: Users create named subscriptions that target specific sources (services), event types, and metadata filters. A subscription specifies which channels to deliver through and at what frequency
- **NATS JetStream Consumption**: Durable, pull-based consumer that processes events from all platform service streams with at-least-once delivery guarantees
- **Metadata Filter Engine**: JSONB-based filter rules matched against event metadata using operators -- `$eq`, `$in`, `$contains`, `$regex`, `$gt`, `$lt`, `$gte`, `$lte`. Supports filtering by tags, product model, resource type, category, and any service-specific metadata
- **Pluggable Dispatch Channels**: Trait-based plugin architecture for notification delivery. Built-in dispatchers for Email (SMTP), Slack (webhooks/Bot API), Microsoft Teams (webhooks), Matrix (client-server API), Discord (webhooks), and generic HTTP webhooks
- **Digest Scheduling**: Notifications can be delivered immediately or batched into hourly, daily, or weekly digests. A background scheduler flushes digest queues on their configured schedule
- **Notification History**: Append-only log of every dispatched notification with delivery status, timestamps, and error details for audit and troubleshooting
- **Subscription Testing**: Send a test notification through a subscription's configured channels to verify delivery before relying on it
- **Event-Level Access Control**: Source services annotate events with an optional access requirement (Keto namespace, object, and relation). Nuntius checks Ory Keto at dispatch time to verify the subscription owner has permission to see the resource that triggered the event. Events without an access annotation are treated as public
- **Channel Discovery**: Query which dispatch plugins are enabled in the current deployment

### Technical Features

- **GraphQL API**: Modern, type-safe API using async-graphql with introspection and a built-in playground
- **At-Least-Once Delivery**: NATS JetStream durable consumers with explicit acknowledgement ensure no events are lost
- **Subscription Caching**: Enabled subscriptions are cached in memory and refreshed periodically, avoiding per-event database queries
- **Retry with Backoff**: Failed dispatches are retried with configurable exponential backoff per channel
- **No PII Storage**: Only opaque subject identifiers from Ory Kratos -- identity is never stored in Nuntius. Email addresses for delivery are resolved from Ory Kratos at dispatch time
- **Authentication & Authorisation**: Ory ecosystem integration with Zanzibar-style fine-grained permissions via Ory Keto
- **Comprehensive Audit Logging**: Tamper-evident logs of all mutations referencing subject IDs, never personal data
- **API Rate Limiting**: Powered by the `governor` crate with configurable global, per-user, and per-IP limits and burst allowance
- **OpenTelemetry Integration**: Distributed tracing, Prometheus metrics, and structured logging
- **Containerised Deployment**: Docker and Kubernetes ready with Helm charts

## Architecture

### Project Structure

```
nuntius/
├── Cargo.toml                  # Workspace configuration
├── Dockerfile                  # Container build configuration
├── README.md                   # This file
├── k8s/                        # Kubernetes deployment manifests
│   ├── deployment.yaml
│   ├── service.yaml
│   └── helm/
│       └── nuntius/
│           ├── Chart.yaml
│           ├── values.yaml
│           └── templates/
├── core/                       # Domain models and business logic
│   ├── Cargo.toml
│   └── src/
│       ├── lib.rs
│       ├── errors.rs
│       ├── models/
│       │   ├── mod.rs
│       │   ├── subscription.rs
│       │   ├── notification.rs
│       │   └── event.rs
│       ├── types.rs
│       ├── matching.rs             # Filter evaluation engine
│       └── traits.rs               # NotificationDispatcher trait
├── db/                         # Database layer and migrations
│   ├── Cargo.toml
│   ├── sqlx.toml
│   ├── migrations/
│   │   ├── 00000000000000_initial_setup/
│   │   ├── 00000000000001_create_subscriptions/
│   │   ├── 00000000000002_create_notification_log/
│   │   ├── 00000000000003_create_digest_queue/
│   │   └── 00000000000004_create_audit_logs/
│   └── src/
│       ├── lib.rs
│       ├── connection.rs
│       ├── models.rs
│       └── repositories/
│           ├── mod.rs
│           ├── subscription_repository.rs
│           ├── notification_log_repository.rs
│           ├── digest_queue_repository.rs
│           └── audit_repository.rs
└── api/                        # GraphQL API, NATS consumer, dispatchers
    ├── Cargo.toml
    └── src/
        ├── main.rs
        ├── lib.rs
        ├── config.rs
        ├── graphql/
        │   ├── mod.rs
        │   ├── schema.rs
        │   ├── query.rs
        │   └── mutation.rs
        ├── consumer.rs             # NATS JetStream consumer
        ├── digest.rs               # Digest scheduler
        ├── dispatchers/
        │   ├── mod.rs              # DispatcherManager
        │   ├── email.rs
        │   ├── slack.rs
        │   ├── teams.rs
        │   ├── matrix.rs
        │   ├── discord.rs
        │   └── webhook.rs
        ├── middleware/
        │   ├── mod.rs
        │   ├── auth.rs
        │   └── tracing.rs
        └── handlers/
            ├── mod.rs
            └── health.rs
```

### Crate Overview

| Crate | Version | Purpose |
|-------|---------|---------|
| **nuntius-core** | 0.1.0 | Domain models (`Subscription`, `ChannelConfig`, `NotificationLog`, `DigestQueue`), filter matching engine, `NotificationDispatcher` trait, error types, and shared types. No database or network dependencies. |
| **nuntius-db** | 0.1.0 | Database layer built on sqlx. Provides the repository pattern (`SubscriptionRepository`, `NotificationLogRepository`, `DigestQueueRepository`, `AuditLogRepository`), async connection pooling, embedded compile-time migrations, and schema validation. |
| **nuntius-api** | 0.1.0 | Web server (Axum with Tower middleware), GraphQL API (async-graphql), NATS JetStream consumer, digest scheduler, built-in dispatchers, JWT authentication, rate limiting (governor), OpenTelemetry tracing, Prometheus metrics, and configuration management. |

### Technology Stack

| Concern | Choice | Rationale |
|---------|--------|-----------|
| **Language** | Rust 2024 Edition | Performance, safety, single-binary deployment |
| **Web Framework** | Axum with Tower middleware | Async, composable middleware, ergonomic |
| **GraphQL** | async-graphql | Strong typing, introspection, dataloader support |
| **Database** | PostgreSQL 18+ | Mature, JSONB support for filters and event payloads |
| **ORM** | sqlx (async) | Compile-time query checking, migration system |
| **Event Streaming** | NATS JetStream (async-nats) | Durable streams, pull consumers, at-least-once delivery |
| **Email** | lettre | Mature Rust SMTP client |
| **HTTP Clients** | reqwest | Async HTTP for Slack/Teams/Matrix/Discord/webhook dispatch |
| **Authentication** | Ory Oathkeeper (JWT) + Ory Kratos | Zero-trust API gateway, no PII in service |
| **Authorisation** | Ory Keto (Zanzibar) | Fine-grained relation-based access control |
| **Rate Limiting** | governor | Token-bucket rate limiting with burst allowance |
| **Observability** | OpenTelemetry + Prometheus | Vendor-neutral tracing, metrics, structured logging |
| **Containerisation** | Docker + Helm | Kubernetes-native, reproducible deployments |

### System Context

```
┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐
│ Adeptus  │ │ Sparta   │ │ Artemis  │ │ Genesis  │ │ Pactum   │
│ publish  │ │ publish  │ │ publish  │ │ publish  │ │ publish  │
└────┬─────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘
     │            │            │            │            │
     v            v            v            v            v
┌─────────────────────────────────────────────────────────────────┐
│                     NATS JetStream                              │
│  Streams: ADEPTUS_EVENTS, SPARTA_EVENTS, ARTEMIS_EVENTS,        │
│           GENESIS_EVENTS, PACTUM_EVENTS                         │
└────────────────────────────┬────────────────────────────────────┘
                             │ consume (durable, pull-based)
                             v
                    ┌─────────────────┐  permission   ┌───────────────┐
                    │     Nuntius     │──────────────>│   Ory Keto    │
                    │  (subscriptions,│               │ (permissions) │
                    │   matching,     │               └───────────────┘
                    │   dispatch)     │
                    └────────┬────────┘
                             │
              ┌──────┬───────┼───────┬──────┬──────┐
              v      v       v       v      v      v
           Email   Slack   Teams  Matrix Discord Webhook
```

### Data Flow

```
Platform services publish events to NATS JetStream
  |
  |  Per-service streams (ADEPTUS_EVENTS, SPARTA_EVENTS, etc.)
  v
NATS JetStream consumer (durable, pull-based, at-least-once)
  |
  v
Event processing pipeline
  |
  +---> Deserialise PlatformEvent envelope
  +---> Load enabled subscriptions (cached, refreshed periodically)
  +---> For each matching subscription:
  |       +---> Match source + event_type
  |       +---> Evaluate filters against event metadata
  |       +---> If event has access requirement:
  |       |       +---> Check Keto: namespace:object#relation@user:subscriber
  |       |       +---> If denied → skip this subscription (no notification)
  |       +---> If frequency = Immediate:
  |       |       +---> Render notification
  |       |       +---> Dispatch via channel plugin(s)
  |       |       +---> Log result to notification_log
  |       └---> If frequency = *Digest:
  |               └---> Insert into digest_queue
  +---> Ack message
  |
  v
Digest scheduler (background task)
  |
  +---> Every hour: flush HourlyDigest subscriptions
  +---> Every day at configured time: flush DailyDigest
  +---> Every week at configured day+time: flush WeeklyDigest
          |
          +---> Group queued events by subscription
          +---> Render digest notification
          +---> Dispatch via channel plugin(s)
          +---> Log result to notification_log
          +---> Mark digest_queue entries as dispatched
```

## Core Concepts

### Platform Event Envelope

All platform services publish events to NATS JetStream using a common envelope schema. This is the contract between event producers and Nuntius:

```rust
pub struct PlatformEvent {
    pub event_id: Uuid,
    pub event_type: String,           // e.g., "document.updated"
    pub source: String,               // e.g., "adeptus"
    pub timestamp: DateTime,
    pub subject_id: Option<String>,   // Who triggered the event (opaque ID)
    pub resource: EventResource,      // The resource that changed
    pub metadata: serde_json::Value,  // Service-specific metadata
    pub access: Option<EventAccess>,  // Access control requirement (None = public)
}

pub struct EventResource {
    pub resource_type: String,        // e.g., "document", "spare_part", "artifact"
    pub resource_id: String,          // The ID within the source service
    pub name: Option<String>,         // Human-readable name for notification text
    pub url: Option<String>,          // Deep link to the resource
}

pub struct EventAccess {
    pub namespace: String,            // Keto namespace, e.g., "document"
    pub object: String,               // Keto object, e.g., the resource ID
    pub relation: String,             // Keto relation, e.g., "view" or "edit"
}
```

The `metadata` field carries service-specific context -- tags, categories, product models, hardware revisions, urgency levels -- that subscriptions can filter against.

The `access` field is the mechanism by which source services control who can be notified about an event. See [Event-Level Access Control](#event-level-access-control) below.

### NATS JetStream Streams

Each platform service publishes events to its own NATS JetStream stream using hierarchical subjects:

| Service | Stream | Subject Pattern | Example Events |
|---------|--------|-----------------|----------------|
| **Adeptus** | `ADEPTUS_EVENTS` | `adeptus.>` | `adeptus.document.created`, `adeptus.document.updated`, `adeptus.lifecycle.status_changed`, `adeptus.file.uploaded` |
| **Sparta** | `SPARTA_EVENTS` | `sparta.>` | `sparta.part.created`, `sparta.part.updated`, `sparta.part.lifecycle_changed`, `sparta.media.uploaded`, `sparta.compatibility.updated` |
| **Artemis** | `ARTEMIS_EVENTS` | `artemis.>` | `artemis.artifact.uploaded`, `artemis.artifact.lifecycle_changed`, `artemis.product.created` |
| **Genesis** | `GENESIS_EVENTS` | `genesis.>` | `genesis.unit.produced`, `genesis.unit.status_changed`, `genesis.service_event.recorded`, `genesis.firmware.updated` |
| **Pactum** | `PACTUM_EVENTS` | `pactum.>` | `pactum.license.version_published`, `pactum.consent.withdrawn` |

Stream configuration:

```json
{
  name: "<SERVICE>_EVENTS",
  subjects: ["<service>.>"],
  retention: "limits",
  max_age: 2592000000000000,  // 30 days in nanoseconds
  max_msgs: 1000000,
  storage: "file",
  replicas: 3
}
```

Nuntius creates a single durable consumer per stream (e.g., `nuntius-adeptus-consumer`) with pull-based delivery and explicit acknowledgement. This guarantees at-least-once processing -- if Nuntius crashes mid-processing, unacknowledged messages are redelivered.

### Subscription

A **subscription** is a user-defined rule that matches incoming events and routes notifications to specified channels. Each subscription targets:

- **Source** -- which service's events to match (`adeptus`, `sparta`, `artemis`, `genesis`, `pactum`, or `*` for all services)
- **Event types** -- which event types within that source (`document.updated`, `part.lifecycle_changed`, or `*` for all)
- **Filters** -- JSONB rules matched against event metadata (tags, product model, resource type, category, etc.)
- **Channels** -- where to deliver (email, Slack, Teams, Matrix, Discord, webhook) with per-channel configuration
- **Frequency** -- when to deliver (immediately, or batched into hourly/daily/weekly digests)

Users can create multiple subscriptions with different scopes and delivery preferences. For example, one subscription for immediate Slack alerts when a safety note is published, and another for a weekly email digest of all firmware updates.

### Channel Configuration

Each subscription specifies one or more delivery channels with per-channel configuration:

```rust
pub struct ChannelConfig {
    pub channel: Channel,
    pub target: String,               // Channel-specific target
    pub config: serde_json::Value,    // Channel-specific extra config
}
```

The `target` field is interpreted differently per channel:

| Channel | Target | Notes |
|---------|--------|-------|
| `Email` | Resolved from Ory Kratos | Email address looked up from subject ID at dispatch time |
| `Slack` | Slack channel ID or webhook URL | Per-subscription override of the default webhook |
| `Teams` | Teams incoming webhook URL | |
| `Matrix` | Matrix room ID (e.g., `!abc:matrix.example.com`) | |
| `Discord` | Discord webhook URL | |
| `Webhook` | HTTP endpoint URL | Generic POST with configurable headers |

### Notification Dispatch

When an event matches a subscription, Nuntius renders a channel-agnostic notification and passes it to the appropriate dispatcher plugin:

```rust
pub struct RenderedNotification {
    pub title: String,
    pub body: String,          // Markdown-formatted
    pub source: String,        // Service name
    pub event_type: String,
    pub resource_url: Option<String>,
    pub timestamp: DateTime,
    pub metadata: serde_json::Value,
}
```

Each dispatcher adapts the rendered notification to its channel's format -- Slack blocks, Teams adaptive cards, Matrix formatted messages, Discord embeds, plain-text email, HTML email, or a JSON webhook payload.

### Digest Scheduling

Subscriptions with a digest frequency (`HourlyDigest`, `DailyDigest`, `WeeklyDigest`) do not dispatch immediately. Instead, matching events are queued in the `digest_queue` table. A background scheduler runs on a timer and flushes the queue:

- **Hourly**: Every hour on the hour
- **Daily**: Once per day at a configurable time (default 08:00 UTC)
- **Weekly**: Once per week on a configurable day and time (default Monday 08:00 UTC)

When flushing, the scheduler groups queued events by subscription, renders a single digest notification containing all events since the last flush, and dispatches it through the subscription's configured channels.

### Event Matching and Filters

Subscriptions define optional JSONB filters that are evaluated against the event's metadata and resource fields:

```json
{
  "metadata.tags": { "$contains": "firmware" },
  "resource.resource_type": { "$in": ["document", "artifact"] },
  "metadata.product_model": { "$eq": "PSU5K" }
}
```

**Filter operators:**

| Operator | Description | Example |
|----------|-------------|---------|
| `$eq` | Exact match | `{ "metadata.category": { "$eq": "safety_note" } }` |
| `$in` | Value in list | `{ "resource.resource_type": { "$in": ["document", "artifact"] } }` |
| `$contains` | Array contains value | `{ "metadata.tags": { "$contains": "firmware" } }` |
| `$regex` | Regex match on string | `{ "resource.name": { "$regex": "^PSU.*Manual" } }` |
| `$gt` | Greater than | `{ "metadata.priority": { "$gt": 3 } }` |
| `$lt` | Less than | `{ "metadata.priority": { "$lt": 8 } }` |
| `$gte` | Greater than or equal | `{ "metadata.version_major": { "$gte": 2 } }` |
| `$lte` | Less than or equal | `{ "metadata.days_until_expiry": { "$lte": 30 } }` |

Filter paths use dot notation to traverse nested JSON. If a filter field does not exist in the event, the filter does not match (fails open for missing fields). Multiple filter rules are combined with AND logic -- all rules must match for the subscription to fire.

### Event-Level Access Control

Not all events should be visible to all users. A document in Review status, an artifact in Early Access, or a unit recall initiated by the engineering team may be restricted to specific roles. Source services control this by populating the `access` field on the `PlatformEvent` envelope.

#### How It Works

1. The source service decides, at publish time, what permission is required to see this event. It encodes this as an `EventAccess` struct containing the Keto namespace, object, and relation.
2. When Nuntius matches an event against a subscription, it checks whether the `access` field is present.
3. If `access` is `None`, the event is public -- any matching subscription receives a notification.
4. If `access` is present, Nuntius queries Ory Keto: `namespace:object#relation@user:subscriber_subject_id`. If Keto returns `false`, the subscription is skipped silently -- no notification is dispatched and no error is logged.

```
Event arrives with access = Some(EventAccess {
    namespace: "document",
    object: "manual-psu-5000-draft-v3",
    relation: "edit",
})

Subscription owner: user:abc123 (normal user)
  → Keto check: document:manual-psu-5000-draft-v3#edit@user:abc123
  → Keto returns false → skip, no notification

Subscription owner: user:editor456 (documentation editor)
  → Keto check: document:manual-psu-5000-draft-v3#edit@user:editor456
  → Keto returns true → dispatch notification
```

#### What Source Services Publish

Each service decides the access rule per event based on its own domain logic:

| Service | Event Scenario | `access` Value |
|---------|---------------|---------------|
| **Adeptus** | Published safety note | `None` (public) |
| **Adeptus** | Document entering Review | `{ namespace: "document", object: "<doc-id>", relation: "edit" }` |
| **Adeptus** | Draft document created | `{ namespace: "document", object: "<doc-id>", relation: "edit" }` |
| **Sparta** | Part lifecycle changed to End of Life | `None` (public) |
| **Sparta** | Internal part created (not yet available) | `{ namespace: "spare_part", object: "<part-id>", relation: "edit" }` |
| **Artemis** | Stable artifact uploaded | `None` (public) |
| **Artemis** | Early Access artifact uploaded | `{ namespace: "artifact", object: "<artifact-id>", relation: "download" }` |
| **Genesis** | Unit produced | `{ namespace: "unit", object: "<serial>", relation: "view" }` |
| **Genesis** | Unit recalled | `{ namespace: "unit", object: "*", relation: "admin" }` |
| **Pactum** | License version published | `{ namespace: "license", object: "*", relation: "manage" }` |

The key principle is that **the source service owns the access rules**. Nuntius does not interpret what "Review" or "Early Access" means -- it just enforces the Keto check that the source service requested. This keeps Nuntius decoupled from the domain logic of each service.

#### Performance Considerations

Access checks add a Keto round-trip per matched subscription per access-controlled event. To keep this efficient:

- **Public events skip Keto entirely** -- when `access` is `None`, there is no Keto call. Most events (published documents, stable artifacts, available parts) are public. The access check only applies to restricted events.
- **Keto response caching** -- Nuntius caches Keto responses for a short TTL (configurable, default 60 seconds). If the same user's permission is checked multiple times within the TTL, only one Keto call is made.
- **Batch checking** -- When a single event matches multiple subscriptions, Nuntius batches the Keto checks for that event's access requirement across all matched subscribers, reducing round-trips.

## Domain Model

### Entity Relationship Overview

```
┌────────────────────────────────────────────────────────────────────┐
│                         Subscription                               │
│  subject_id, name, source, event_types, filters, channels,         │
│  frequency, enabled                                                │
└────────────┬───────────────────────────────────────────────────────┘
             │ 1:N
             v
┌────────────────────────────────────────────────────────────────────┐
│                       NotificationLog                              │
│  event_id, channel, target, status, error_message, dispatched_at   │
└────────────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────────────┐
│                         Subscription                               │
└────────────┬───────────────────────────────────────────────────────┘
             │ 1:N (for digest-frequency subscriptions)
             v
┌────────────────────────────────────────────────────────────────────┐
│                        DigestQueue                                 │
│  event_id, event_payload, queued_at, dispatched                    │
└────────────────────────────────────────────────────────────────────┘
```

### Core Entities

#### Subscription

A user's request to be notified about specific events from specific sources.

```rust
pub struct Subscription {
    pub id: Uuid,
    pub subject_id: String,            // Opaque user ID from Ory Kratos
    pub name: String,                  // User-defined name (e.g., "PSU-5000 firmware updates")
    pub source: String,                // Service filter: "adeptus", "sparta", "*", etc.
    pub event_types: Vec<String>,      // Event type patterns: ["document.updated", "*"]
    pub filters: serde_json::Value,    // JSONB filter rules against event metadata
    pub channels: Vec<ChannelConfig>,  // Where to deliver (with per-channel config)
    pub frequency: Frequency,          // Immediate, HourlyDigest, DailyDigest, WeeklyDigest
    pub enabled: bool,
    pub created_at: DateTime,
    pub updated_at: DateTime,
}
```

#### NotificationLog

An append-only record of every dispatched notification for audit and troubleshooting.

```rust
pub struct NotificationLog {
    pub id: Uuid,
    pub subscription_id: Uuid,         // FK to subscriptions
    pub event_id: Uuid,                // The platform event that triggered this
    pub channel: Channel,              // Which channel was used
    pub target: String,                // Where it was sent (channel-specific)
    pub status: DeliveryStatus,        // Delivered, Failed, Pending, Retrying
    pub error_message: Option<String>, // Error details if failed
    pub dispatched_at: DateTime,       // When dispatch was attempted
    pub delivered_at: Option<DateTime>,// When delivery was confirmed
}
```

#### DigestQueue

Pending events awaiting digest dispatch. Events are queued here when a subscription has a digest frequency, then flushed by the scheduler.

```rust
pub struct DigestQueue {
    pub id: Uuid,
    pub subscription_id: Uuid,         // FK to subscriptions
    pub event_id: Uuid,                // The platform event
    pub event_payload: serde_json::Value, // Full event for rendering at flush time
    pub queued_at: DateTime,
    pub dispatched: bool,              // Marked true after digest is sent
}
```

### Enumerations

```rust
pub enum Channel {
    Email,
    Slack,
    Teams,
    Matrix,
    Discord,
    Webhook,
}

pub enum Frequency {
    Immediate,
    HourlyDigest,
    DailyDigest,
    WeeklyDigest,
}

pub enum DeliveryStatus {
    Pending,
    Delivered,
    Failed,
    Retrying,
}

pub enum AuditAction {
    SubscriptionCreated,
    SubscriptionUpdated,
    SubscriptionDeleted,
    SubscriptionToggled,
    NotificationDispatched,
    DigestFlushed,
}
```

## Dispatch Plugin System

Nuntius uses a trait-based plugin architecture for notification delivery, following the same pattern as Sparta's external system integrations.

### NotificationDispatcher Trait

```rust
#[async_trait]
pub trait NotificationDispatcher: Send + Sync {
    /// Unique plugin identifier (e.g., "email", "slack")
    fn id(&self) -> &str;

    /// Human-readable name (e.g., "Email (SMTP)", "Slack Webhooks")
    fn name(&self) -> &str;

    /// Which channel this dispatcher handles
    fn channel(&self) -> Channel;

    /// Dispatch a single notification
    async fn dispatch(
        &self,
        target: &str,
        notification: &RenderedNotification,
    ) -> Result<DispatchResult, DispatchError>;

    /// Dispatch a digest (batch of notifications)
    async fn dispatch_digest(
        &self,
        target: &str,
        notifications: &[RenderedNotification],
        period: &DigestPeriod,
    ) -> Result<DispatchResult, DispatchError>;

    /// Health check for this dispatcher's external dependency
    async fn health_check(&self) -> Result<(), DispatchError>;
}
```

### Built-in Dispatchers

All dispatchers are compiled into the Nuntius binary and enabled/disabled via configuration:

| Dispatcher | Channel | Transport | Notes |
|-----------|---------|-----------|-------|
| **EmailDispatcher** | `Email` | SMTP via `lettre` | From address, reply-to, HTML + plain-text multipart |
| **SlackDispatcher** | `Slack` | HTTP via `reqwest` | Incoming webhooks or Bot API; renders Slack blocks |
| **TeamsDispatcher** | `Teams` | HTTP via `reqwest` | Incoming webhooks; renders adaptive cards |
| **MatrixDispatcher** | `Matrix` | HTTP via `reqwest` | Client-server API; renders formatted messages |
| **DiscordDispatcher** | `Discord` | HTTP via `reqwest` | Webhooks; renders Discord embeds |
| **WebhookDispatcher** | `Webhook` | HTTP via `reqwest` | Generic POST with configurable headers and auth |

### DispatcherManager

The `DispatcherManager` loads and manages all enabled dispatchers at startup:

```rust
pub struct DispatcherManager {
    dispatchers: HashMap<Channel, Arc<dyn NotificationDispatcher>>,
}

impl DispatcherManager {
    /// Get the dispatcher for a specific channel
    pub fn get(&self, channel: &Channel) -> Option<&Arc<dyn NotificationDispatcher>>;

    /// List all enabled channels
    pub fn available_channels(&self) -> Vec<ChannelInfo>;

    /// Run health checks on all dispatchers
    pub async fn health_check_all(&self) -> HashMap<Channel, Result<(), DispatchError>>;
}
```

### Retry Behaviour

Each dispatcher has configurable retry behaviour:

```toml
[dispatch.email.retry]
max_retries = 3
initial_delay_ms = 1000
backoff_multiplier = 2.0
```

Failed dispatches are retried with exponential backoff. After exhausting retries, the notification is logged as `Failed` with the error message in the `notification_log` table.

## Database Schema

Nuntius uses PostgreSQL with sqlx (async, compile-time checked queries) for the persistence layer. All tables use UUIDs as primary keys and include standard timestamp columns.

### Tables

#### `subscriptions`

User-defined notification subscriptions.

```sql
CREATE TABLE subscriptions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    subject_id      VARCHAR(255) NOT NULL,
    name            VARCHAR(500) NOT NULL,
    source          VARCHAR(100) NOT NULL,
    event_types     TEXT[] NOT NULL,
    filters         JSONB NOT NULL DEFAULT '{}',
    channels        JSONB NOT NULL,
    frequency       VARCHAR(50) NOT NULL DEFAULT 'immediate',
    enabled         BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_subscriptions_subject_id ON subscriptions (subject_id);
CREATE INDEX idx_subscriptions_source ON subscriptions (source);
CREATE INDEX idx_subscriptions_frequency ON subscriptions (frequency);

-- Partial index for the hot path: only enabled subscriptions are loaded into cache
CREATE INDEX idx_subscriptions_enabled ON subscriptions (source, enabled)
    WHERE enabled = true;
```

#### `notification_log`

Append-only record of every dispatched notification.

```sql
CREATE TABLE notification_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    subscription_id UUID NOT NULL REFERENCES subscriptions(id),
    event_id        UUID NOT NULL,
    channel         VARCHAR(50) NOT NULL,
    target          VARCHAR(500) NOT NULL,
    status          VARCHAR(50) NOT NULL,
    error_message   TEXT,
    dispatched_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    delivered_at    TIMESTAMPTZ
);

CREATE INDEX idx_notification_log_subscription_id ON notification_log (subscription_id);
CREATE INDEX idx_notification_log_event_id ON notification_log (event_id);
CREATE INDEX idx_notification_log_status ON notification_log (status);
CREATE INDEX idx_notification_log_dispatched_at ON notification_log (dispatched_at);
```

#### `digest_queue`

Pending events awaiting digest dispatch.

```sql
CREATE TABLE digest_queue (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    subscription_id UUID NOT NULL REFERENCES subscriptions(id),
    event_id        UUID NOT NULL,
    event_payload   JSONB NOT NULL,
    queued_at       TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    dispatched      BOOLEAN NOT NULL DEFAULT false
);

CREATE INDEX idx_digest_queue_subscription_id ON digest_queue (subscription_id);
CREATE INDEX idx_digest_queue_queued_at ON digest_queue (queued_at);

-- Partial index for efficient flush: only undispatched entries
CREATE INDEX idx_digest_queue_pending ON digest_queue (subscription_id, queued_at)
    WHERE dispatched = false;
```

#### `audit_logs`

Standard platform audit log table. Records every mutation with the subject ID, action, and a JSONB diff of changes.

```sql
CREATE TABLE audit_logs (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    entity_type VARCHAR(100) NOT NULL,
    entity_id   UUID NOT NULL,
    action      VARCHAR(50) NOT NULL,
    user_id     VARCHAR(255) NOT NULL,
    changes     JSONB NOT NULL DEFAULT '{}',
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_audit_logs_entity ON audit_logs (entity_type, entity_id);
CREATE INDEX idx_audit_logs_user_id ON audit_logs (user_id);
CREATE INDEX idx_audit_logs_created_at ON audit_logs (created_at);
```

### Schema Design Principles

- **Subscription caching**: The `idx_subscriptions_enabled` partial index accelerates the hot path -- loading all enabled subscriptions into the in-memory cache. The consumer never queries the database per-event; it reads from cache and refreshes periodically.
- **Append-only notification log**: The `notification_log` table is insert-only. Delivery status updates (e.g., `Pending` to `Delivered`) are the only exception. This provides a tamper-evident audit trail of all dispatch activity.
- **Efficient digest flush**: The `idx_digest_queue_pending` partial index on `WHERE dispatched = false` ensures the scheduler can quickly find pending entries without scanning dispatched rows.
- **JSONB for variable structure**: Subscription filters, channel configuration, and event payloads use JSONB columns to accommodate the full range of event metadata from different services without schema changes.
- **External references as strings**: Subject IDs, event IDs, and channel targets are stored as opaque strings. Nuntius never joins across service databases.

## API Reference (GraphQL)

Nuntius exposes a GraphQL API at `/graphql` for managing subscriptions and viewing notification history.

### Types

```graphql
scalar DateTime
scalar UUID
scalar JSON

type Subscription {
  id: UUID!
  subjectId: String!
  name: String!
  source: String!
  eventTypes: [String!]!
  filters: JSON!
  channels: [ChannelConfig!]!
  frequency: Frequency!
  enabled: Boolean!
  createdAt: DateTime!
  updatedAt: DateTime!
}

type ChannelConfig {
  channel: Channel!
  target: String!
  config: JSON
}

enum Channel {
  EMAIL
  SLACK
  TEAMS
  MATRIX
  DISCORD
  WEBHOOK
}

enum Frequency {
  IMMEDIATE
  HOURLY_DIGEST
  DAILY_DIGEST
  WEEKLY_DIGEST
}

type NotificationLog {
  id: UUID!
  subscriptionId: UUID!
  eventId: UUID!
  channel: Channel!
  target: String!
  status: DeliveryStatus!
  errorMessage: String
  dispatchedAt: DateTime!
  deliveredAt: DateTime
}

enum DeliveryStatus {
  PENDING
  DELIVERED
  FAILED
  RETRYING
}

type ChannelInfo {
  channel: Channel!
  name: String!
  enabled: Boolean!
  healthy: Boolean!
}
```

### Queries

```graphql
type Query {
  # --- Subscription Management ---

  # List the caller's own subscriptions
  mySubscriptions(pagination: Pagination): SubscriptionConnection!

  # Get a specific subscription by ID (must be owned by the caller)
  subscription(id: UUID!): Subscription

  # --- Notification History ---

  # Delivery history for a specific subscription
  notificationHistory(
    subscriptionId: UUID!
    status: DeliveryStatus
    from: DateTime
    to: DateTime
    pagination: Pagination
  ): NotificationLogConnection!

  # --- Channel Discovery ---

  # Which dispatch channels are enabled in this deployment
  availableChannels: [ChannelInfo!]!
}
```

### Mutations

```graphql
type Mutation {
  # --- Subscription Management ---

  # Create a new subscription
  createSubscription(input: CreateSubscriptionInput!): Subscription!

  # Update an existing subscription
  updateSubscription(input: UpdateSubscriptionInput!): Subscription!

  # Delete a subscription
  deleteSubscription(id: UUID!): Boolean!

  # Enable or disable a subscription
  toggleSubscription(id: UUID!, enabled: Boolean!): Subscription!

  # --- Testing ---

  # Send a test notification through a subscription's channels
  testSubscription(id: UUID!): NotificationLog!
}
```

### Input Types

```graphql
input CreateSubscriptionInput {
  name: String!
  source: String!                    # "adeptus", "sparta", "*", etc.
  eventTypes: [String!]!             # ["document.updated", "*"]
  filters: JSON                      # Optional JSONB filter rules
  channels: [ChannelConfigInput!]!
  frequency: Frequency!
  # Subject ID extracted from JWT, not provided by client
}

input UpdateSubscriptionInput {
  id: UUID!
  name: String
  source: String
  eventTypes: [String!]
  filters: JSON
  channels: [ChannelConfigInput!]
  frequency: Frequency
}

input ChannelConfigInput {
  channel: Channel!
  target: String!
  config: JSON
}

input Pagination {
  first: Int
  after: String
  last: Int
  before: String
}
```

### Supporting Types

```graphql
type SubscriptionConnection {
  edges: [SubscriptionEdge!]!
  pageInfo: PageInfo!
  totalCount: Int!
}

type SubscriptionEdge {
  node: Subscription!
  cursor: String!
}

type NotificationLogConnection {
  edges: [NotificationLogEdge!]!
  pageInfo: PageInfo!
  totalCount: Int!
}

type NotificationLogEdge {
  node: NotificationLog!
  cursor: String!
}

type PageInfo {
  hasNextPage: Boolean!
  hasPreviousPage: Boolean!
  startCursor: String
  endCursor: String
}
```

### Example Queries

**Create a subscription for immediate Slack alerts when safety notes are published:**

```graphql
mutation AlertOnSafetyNotes {
  createSubscription(input: {
    name: "Safety note publications"
    source: "adeptus"
    eventTypes: ["lifecycle.status_changed"]
    filters: {
      "metadata.category": { "$eq": "safety_note" },
      "metadata.new_status": { "$eq": "published" }
    }
    channels: [
      {
        channel: SLACK
        target: "#safety-alerts"
        config: { "mention": "@channel" }
      }
    ]
    frequency: IMMEDIATE
  }) {
    id
    name
    enabled
  }
}
```

**Create a weekly digest of all firmware updates across services:**

```graphql
mutation WeeklyFirmwareDigest {
  createSubscription(input: {
    name: "Weekly firmware update digest"
    source: "*"
    eventTypes: ["*"]
    filters: {
      "metadata.tags": { "$contains": "firmware" }
    }
    channels: [
      {
        channel: EMAIL
        target: ""
        config: {}
      }
    ]
    frequency: WEEKLY_DIGEST
  }) {
    id
    name
    frequency
  }
}
```

**Subscribe to spare part lifecycle changes for a specific product model:**

```graphql
mutation TrackPSU5KParts {
  createSubscription(input: {
    name: "PSU-5000 spare part changes"
    source: "sparta"
    eventTypes: ["part.lifecycle_changed", "part.updated", "compatibility.updated"]
    filters: {
      "metadata.product_model": { "$eq": "PSU5K" }
    }
    channels: [
      {
        channel: TEAMS
        target: "https://outlook.office.com/webhook/abc123"
        config: {}
      },
      {
        channel: EMAIL
        target: ""
        config: {}
      }
    ]
    frequency: DAILY_DIGEST
  }) {
    id
    name
    channels { channel target }
  }
}
```

**List your subscriptions:**

```graphql
query MySubscriptions {
  mySubscriptions(pagination: { first: 20 }) {
    edges {
      node {
        id
        name
        source
        eventTypes
        channels { channel target }
        frequency
        enabled
      }
    }
    totalCount
  }
}
```

**View notification history for a subscription:**

```graphql
query DeliveryHistory {
  notificationHistory(
    subscriptionId: "sub-uuid-here"
    status: FAILED
    pagination: { first: 10 }
  ) {
    edges {
      node {
        id
        eventId
        channel
        target
        status
        errorMessage
        dispatchedAt
      }
    }
    totalCount
  }
}
```

**Test a subscription's delivery channels:**

```graphql
mutation TestMySubscription {
  testSubscription(id: "sub-uuid-here") {
    id
    channel
    status
    dispatchedAt
  }
}
```

**Check available dispatch channels:**

```graphql
query Channels {
  availableChannels {
    channel
    name
    enabled
    healthy
  }
}
```

### REST Endpoints

In addition to the GraphQL API, Nuntius exposes REST endpoints for operational concerns:

- `GET /health` -- Health check with component status (database, NATS connectivity, dispatcher health)
- `GET /ready` -- Kubernetes readiness probe
- `GET /live` -- Kubernetes liveness probe
- `GET /metrics` -- Prometheus metrics endpoint

## Cross-Service Integration

Nuntius is a pure event consumer. It does not provide data to other services -- it consumes their events and delivers notifications to users.

### Event Publishing Contract

Each platform service publishes events to its own NATS JetStream stream. The publishing code follows this pattern (from the Adeptus implementation in flux/CONCEPT.md):

```rust
use async_nats::jetstream;

async fn publish_event(
    js: &jetstream::Context,
    subject: &str,
    event: &PlatformEvent,
) -> Result<(), Error> {
    let message = serde_json::to_vec(event)?;

    js.publish(subject, message.into())
        .await?
        .await?;

    Ok(())
}

// Example: Adeptus publishes a document update (published document — public)
publish_event(
    &js_context,
    "adeptus.document.updated",
    &PlatformEvent {
        event_id: Uuid::new_v4(),
        event_type: "document.updated".into(),
        source: "adeptus".into(),
        timestamp: Utc::now(),
        subject_id: Some(subject_id.clone()),
        resource: EventResource {
            resource_type: "document".into(),
            resource_id: document.id.to_string(),
            name: Some(document.title.clone()),
            url: Some(format!("/documents/{}", document.id)),
        },
        metadata: serde_json::json!({
            "tags": document.tags,
            "category": document.category,
            "language": document.language,
        }),
        access: None,  // Published document — any subscriber can be notified
    }
).await?;

// Example: Adeptus publishes a document entering Review (restricted)
publish_event(
    &js_context,
    "adeptus.lifecycle.status_changed",
    &PlatformEvent {
        event_id: Uuid::new_v4(),
        event_type: "lifecycle.status_changed".into(),
        source: "adeptus".into(),
        timestamp: Utc::now(),
        subject_id: Some(subject_id.clone()),
        resource: EventResource {
            resource_type: "document".into(),
            resource_id: document.id.to_string(),
            name: Some(document.title.clone()),
            url: Some(format!("/documents/{}", document.id)),
        },
        metadata: serde_json::json!({
            "old_status": "draft",
            "new_status": "review",
            "category": document.category,
        }),
        // Only users with edit permission on this document will be notified
        access: Some(EventAccess {
            namespace: "document".into(),
            object: document.id.to_string(),
            relation: "edit".into(),
        }),
    }
).await?;
```

Services are responsible for publishing events at the right moments in their business logic. The source service decides the access control requirement per event -- Nuntius enforces it generically via Keto without understanding the source service's domain logic.

### Integration Points

#### With Adeptus (Technical Documentation)

Adeptus publishes events when documents are created, updated, have their lifecycle status changed, or when files are uploaded. These events carry metadata including document type (manual, safety note, service bulletin), tags, category, and language. Events for documents in Draft or Review status include an `access` requirement (`document:<id>#edit`) so that only editors and reviewers are notified. Events for Published documents have `access: None` and are visible to all subscribers.

**Example use case:** A field service team subscribes to `adeptus.lifecycle.status_changed` filtered by `metadata.category = "safety_note"` with immediate Slack delivery. When a safety note is published, the team gets an instant alert. When a safety note enters Review, only editors with `document#edit` permission on that document are notified -- the field service team's subscription matches but is silently skipped by the Keto access check.

#### With Sparta (Spare Parts)

Sparta publishes events when parts are created, updated, have their lifecycle changed (e.g., Available to End of Life), when media is uploaded, or when compatibility matrices are updated.

**Example use case:** A product manager subscribes to `sparta.part.lifecycle_changed` filtered by `metadata.product_model = "PSU5K"` with a daily email digest. They receive a daily summary of spare part status changes for their product.

#### With Artemis (Software Artifacts)

Artemis publishes events when artifacts are uploaded, have their lifecycle changed (e.g., Beta to Stable), or when new products are created.

**Example use case:** QA engineers subscribe to `artemis.artifact.uploaded` filtered by `metadata.tags contains "firmware"` with immediate email delivery. They are notified as soon as a new firmware build is available for testing.

#### With Genesis (Unit Lifecycle)

Genesis publishes events when units are produced, have their status changed, when service events are recorded, or when firmware is updated.

**Example use case:** A manufacturing operations team subscribes to `genesis.unit.status_changed` filtered by `metadata.new_status = "recalled"` with immediate Teams delivery. They are notified immediately when any unit enters recall status.

#### With Pactum (Consent Management)

Pactum publishes events when new license versions are published or when consent is withdrawn.

**Example use case:** The legal team subscribes to `pactum.license.version_published` with immediate email delivery. They are notified whenever a new version of any license or terms document goes live.

### No PII in Nuntius

Following the platform pattern, Nuntius stores only opaque identifiers:

- `subject_id` in subscriptions and audit logs -- the opaque user ID from Ory Kratos
- Channel targets that require personal information (email addresses) are resolved at dispatch time by querying Ory Kratos for the email associated with a subject ID
- Channel targets that are infrastructure (webhook URLs, Slack channel IDs, Matrix room IDs) are stored as-is in the subscription configuration
- Notification logs reference subject IDs and channel targets, never personal data

## Authentication & Permissions

Nuntius follows the platform-wide authentication and authorisation architecture using the Ory ecosystem.

### Authentication Flow

1. Client authenticates via Ory Kratos (login) and obtains an OAuth2 token from Ory Hydra
2. Requests pass through Ory Oathkeeper, which validates the JWT and extracts the subject identifier
3. Nuntius receives the authenticated request with a verified subject ID in the request context
4. Users can only manage their own subscriptions -- the subject ID from the JWT scopes all operations

### Permission Model (Ory Keto)

Access control is expressed as Zanzibar-style relation tuples. Most operations in Nuntius are self-service (users manage their own subscriptions), but administrative actions require explicit permissions.

#### Relation Tuples

```
# Any authenticated user can manage their own subscriptions
# (enforced by the application -- subject ID from JWT must match subscription owner)

# Platform admins can view all subscriptions and notification logs
subscription:*#admin@group:platform-admin#member

# Operations team can view notification logs and dispatcher health
notification:*#view@group:operations#member
```

#### Permission Matrix

| Action | Any User | Platform Admin | Operations |
|--------|----------|---------------|------------|
| Create own subscriptions | Yes | Yes | -- |
| View own subscriptions | Yes | Yes | -- |
| Update own subscriptions | Yes | Yes | -- |
| Delete own subscriptions | Yes | Yes | -- |
| Test own subscriptions | Yes | Yes | -- |
| View own notification history | Yes | Yes | -- |
| View all subscriptions | -- | Yes | -- |
| View all notification logs | -- | Yes | Yes |
| View dispatcher health | -- | Yes | Yes |
| View audit logs | -- | Yes | -- |

#### Authorisation Flow

```
┌──────────────┐     ┌───────────────┐     ┌──────────────┐
│   Request    │────>│    Nuntius    │────>│   Ory Keto   │
│ (subject ID  │     │ (extract      │     │ (check:      │
│  from JWT)   │     │  resource +   │     │  subscription│
│              │     │  action)      │     │  :*#admin@   │
│              │<────│               │<────│  subject)    │
│ 200 or 403   │     │ allow/deny    │     │ true/false   │
└──────────────┘     └───────────────┘     └──────────────┘
```

**Note on self-service operations:** When a user manages their own subscriptions (create, update, delete, test, view history), Nuntius does not query Keto. The subject ID from the JWT is used to scope all queries -- users can only see and modify subscriptions they own. Keto is only queried for administrative actions (viewing other users' subscriptions, viewing all notification logs).

### Audit Logging

Every mutation in Nuntius produces an audit log entry:

- **Entity type**: Which table was affected (e.g., `subscription`, `notification_log`)
- **Entity ID**: The UUID of the affected record
- **Action**: What was done (e.g., `subscription_created`, `subscription_deleted`, `subscription_toggled`)
- **User ID**: The opaque subject ID from the JWT
- **Changes**: A JSONB diff showing the before/after state

Audit logs are append-only and immutable. They are never deleted or modified.

## Configuration

Nuntius is configured through TOML files and environment variables. Environment variables use the prefix `NUNTIUS__` with double underscores for nested values.

### Configuration Files

- `config/default.toml` -- Default configuration
- `config/local.toml` -- Local overrides (gitignored)
- `.env` -- Environment variables for development

### Server Configuration

```toml
[server]
host = "0.0.0.0"
port = 3005
workers = 4
request_timeout = 30
cors_enabled = true
cors_origins = ["*"]
```

### Database Configuration

```toml
[database]
url = "postgres://nuntius:password@localhost:5432/nuntius"
max_connections = 20
min_connections = 5
auto_migrate = true
```

### NATS Configuration

```toml
[nats]
url = "nats://localhost:4222"
# Credentials for NATS authentication (if enabled)
credentials_file = ""

[nats.consumer]
# How often to refresh the subscription cache from the database
subscription_cache_refresh_seconds = 30
# Maximum number of messages to fetch per pull request
batch_size = 100
# Timeout for pull requests
pull_timeout_ms = 5000
```

### Dispatch Configuration

```toml
[dispatch.email]
enabled = true
smtp_host = "smtp.example.com"
smtp_port = 587
smtp_username = "nuntius@example.com"
smtp_password = ""                   # via env var NUNTIUS__DISPATCH__EMAIL__SMTP_PASSWORD
from_address = "notifications@example.com"
from_name = "Platform Notifications"

[dispatch.email.retry]
max_retries = 3
initial_delay_ms = 1000
backoff_multiplier = 2.0

[dispatch.slack]
enabled = true
default_webhook_url = ""             # per-subscription override possible

[dispatch.slack.retry]
max_retries = 3
initial_delay_ms = 500
backoff_multiplier = 2.0

[dispatch.teams]
enabled = true

[dispatch.teams.retry]
max_retries = 3
initial_delay_ms = 500
backoff_multiplier = 2.0

[dispatch.matrix]
enabled = false
homeserver_url = "https://matrix.example.com"
access_token = ""                    # via env var NUNTIUS__DISPATCH__MATRIX__ACCESS_TOKEN

[dispatch.matrix.retry]
max_retries = 3
initial_delay_ms = 500
backoff_multiplier = 2.0

[dispatch.discord]
enabled = false

[dispatch.discord.retry]
max_retries = 3
initial_delay_ms = 500
backoff_multiplier = 2.0

[dispatch.webhook]
enabled = true
timeout_seconds = 10

[dispatch.webhook.retry]
max_retries = 3
initial_delay_ms = 1000
backoff_multiplier = 2.0
```

### Digest Configuration

```toml
[digest]
# Time of day for daily digests (UTC, 24h format)
daily_flush_hour = 8
daily_flush_minute = 0

# Day and time for weekly digests (0 = Monday, 6 = Sunday)
weekly_flush_day = 0
weekly_flush_hour = 8
weekly_flush_minute = 0
```

### Authentication Configuration

```toml
[auth.ory]
keto_read_url = "http://keto:4466"
keto_write_url = "http://keto:4467"
oathkeeper_url = "http://oathkeeper:4456"
kratos_url = "http://kratos:4433"
```

### Observability Configuration

```toml
[observability.logging]
level = "info"
format = "json"

[observability.tracing]
enabled = true

[observability.tracing.otlp]
endpoint = "http://localhost:4317"

[observability.metrics]
enabled = true
```

### Environment Variables

All configuration keys can be overridden with environment variables using the `NUNTIUS__` prefix:

```bash
# Database
NUNTIUS__DATABASE__URL=postgresql://nuntius:password@host:5432/nuntius

# NATS
NUNTIUS__NATS__URL=nats://nats:4222

# Email dispatch
NUNTIUS__DISPATCH__EMAIL__SMTP_PASSWORD=secret
NUNTIUS__DISPATCH__EMAIL__FROM_ADDRESS=notifications@example.com

# Matrix dispatch
NUNTIUS__DISPATCH__MATRIX__ACCESS_TOKEN=syt_secret_token

# Auth
NUNTIUS__AUTH__ORY__KETO_READ_URL=http://keto:4466
NUNTIUS__AUTH__ORY__KETO_WRITE_URL=http://keto:4467
NUNTIUS__AUTH__ORY__KRATOS_URL=http://kratos:4433

# Observability
NUNTIUS__OBSERVABILITY__TRACING__OTLP__ENDPOINT=http://otel-collector:4317
```

## Development

### Prerequisites

- **Rust** -- 2024 edition (stable toolchain)
- **PostgreSQL 18+**
- **NATS Server** with JetStream enabled
- **sqlx-cli** -- For migration management (`cargo install sqlx-cli --features postgres`)
- Ory stack (Kratos, Hydra, Keto, Oathkeeper) -- via docker-compose or Ory Network

### Setup

```bash
cd nuntius

# Copy and edit environment configuration
cp .env.example .env
# Edit .env with your database URL, NATS URL, and Ory stack endpoints
```

### Database Setup

```bash
# Start PostgreSQL (e.g., via container)
podman run --name nuntius-postgres \
  -e POSTGRES_DB=nuntius \
  -e POSTGRES_USER=nuntius \
  -e POSTGRES_PASSWORD=password \
  -p 5437:5432 -d postgres:18

# Migrations run automatically on server startup (database.auto_migrate = true)
# Or run manually:
sqlx migrate run --source db/migrations --database-url "postgresql://nuntius:password@localhost:5437/nuntius"

# Create a new migration:
sqlx migrate add --source db/migrations create_new_table

# Check migration status:
sqlx migrate info --source db/migrations --database-url "postgresql://nuntius:password@localhost:5437/nuntius"
```

### NATS Setup

```bash
# Start NATS with JetStream enabled (e.g., via container)
podman run --name nuntius-nats \
  -p 4222:4222 \
  -d nats:latest -js

# Verify JetStream is enabled
nats server info --server nats://localhost:4222
```

### Building

```bash
# Build all crates
cargo build

# Build optimised release
cargo build --release

# Check without building
cargo check
```

### Running

```bash
# Run the server (loads .env automatically)
cargo run --bin nuntius-api

# Run with debug logging
RUST_LOG=debug cargo run --bin nuntius-api

# Run with trace-level logging for a specific crate
RUST_LOG=nuntius_api::consumer=trace cargo run --bin nuntius-api
```

The server starts on `http://0.0.0.0:3005` by default. Verify with:

```bash
curl http://localhost:3005/live    # 200 OK (always)
curl http://localhost:3005/ready   # 200 OK if database and NATS are up
curl http://localhost:3005/health  # JSON health report (database, NATS, dispatchers)
```

### Testing

```bash
# Run all tests
cargo test

# Run tests for a specific crate
cargo test -p nuntius-core
cargo test -p nuntius-db
cargo test -p nuntius-api

# Run with output
cargo test -- --nocapture
```

### Code Quality

```bash
cargo fmt --all          # Format all crates
cargo clippy --all       # Lint all crates
```

## Deployment

### Container Image

```dockerfile
FROM docker.io/rust:1.85-bookworm AS builder
WORKDIR /app
COPY . .
RUN cargo build --release

FROM debian:bookworm-slim
RUN apt-get update && apt-get install -y ca-certificates libpq5 && rm -rf /var/lib/apt/lists/*
RUN groupadd -r nuntius && useradd -r -g nuntius nuntius
WORKDIR /app
USER nuntius
COPY --from=builder /app/target/release/nuntius-api /usr/local/bin/nuntius
EXPOSE 3005
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:3005/health || exit 1
CMD ["nuntius"]
```

### Kubernetes

Nuntius is designed as a stateless application that scales horizontally.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nuntius
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nuntius
  template:
    metadata:
      labels:
        app: nuntius
    spec:
      containers:
      - name: nuntius
        image: nuntius:latest
        ports:
        - containerPort: 3005
        env:
        - name: NUNTIUS__DATABASE__URL
          valueFrom:
            secretKeyRef:
              name: nuntius-secrets
              key: database-url
        - name: NUNTIUS__NATS__URL
          valueFrom:
            configMapKeyRef:
              name: nuntius-config
              key: nats-url
        - name: NUNTIUS__DISPATCH__EMAIL__SMTP_PASSWORD
          valueFrom:
            secretKeyRef:
              name: nuntius-secrets
              key: smtp-password
        livenessProbe:
          httpGet:
            path: /live
            port: 3005
          initialDelaySeconds: 5
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 3005
          initialDelaySeconds: 10
          periodSeconds: 5
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 500m
            memory: 512Mi
```

### Environment Checklist

Before deploying to production, ensure the following are configured:

- [ ] `DATABASE_URL` pointing to a PostgreSQL 18+ instance
- [ ] `NATS_URL` pointing to a NATS server with JetStream enabled
- [ ] NATS streams created for all publishing services (ADEPTUS_EVENTS, SPARTA_EVENTS, etc.)
- [ ] Ory stack endpoints (Oathkeeper, Hydra, Keto, Kratos)
- [ ] SMTP credentials for email dispatch (if email channel enabled)
- [ ] Webhook URLs or API tokens for Slack/Teams/Matrix/Discord (if those channels enabled)
- [ ] OpenTelemetry collector endpoint for trace collection
- [ ] TLS termination at the load balancer or ingress controller
- [ ] Digest schedule configured (daily flush time, weekly flush day/time)
