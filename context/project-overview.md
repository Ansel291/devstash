# 🗃️ DevStash — Project Overview

> **One fast, searchable, AI-enhanced hub for all your developer knowledge & resources.**

---

## 📌 Table of Contents

1. [Problem](#-problem)
2. [Target Users](#-target-users)
3. [Core Features](#-core-features)
4. [Tech Stack](#-tech-stack)
5. [Architecture](#-architecture)
6. [Data Model](#-data-model)
7. [Prisma Schema](#-prisma-schema)
8. [Routing](#-routing)
9. [Monetization](#-monetization)
10. [UI / UX](#-ui--ux)
11. [Development Rules](#-development-rules)
12. [Open Questions & Notes](#-open-questions--notes)

---

## 🧩 Problem

Developers keep their essentials scattered across many tools:

| Resource            | Where it usually lives        |
| ------------------- | ----------------------------- |
| Code snippets       | VS Code, Notion               |
| AI prompts          | Chat histories                |
| Context files       | Buried in project folders     |
| Useful links        | Browser bookmarks             |
| Docs                | Random folders                |
| Commands            | `.txt` files                  |
| Project templates   | GitHub Gists                  |
| Terminal commands   | Bash history                  |

This leads to **context switching**, **lost knowledge**, and **inconsistent workflows**.

**DevStash** solves this by giving developers a single place to save, organize, search, and reuse everything.

---

## 👥 Target Users

| Persona                          | Needs                                                   |
| -------------------------------- | ------------------------------------------------------- |
| 🧑‍💻 **Everyday Developer**         | Fast access to snippets, prompts, commands, links       |
| 🤖 **AI-first Developer**         | Saves prompts, contexts, workflows, system messages     |
| 🎓 **Content Creator / Educator** | Stores code blocks, explanations, course notes          |
| 🏗️ **Full-stack Builder**         | Collects patterns, boilerplates, API examples           |

---

## ✨ Core Features

### A. Items & Item Types

Every item has a **type**. DevStash ships with fixed **system types** (cannot be edited or deleted). Users will be able to create **custom types** later (Pro).

| Type       | Content Kind | Icon (Lucide)  | Color                                                    | Plan     |
| ---------- | ------------ | -------------- | -------------------------------------------------------- | -------- |
| Snippet    | `text`       | `Code`         | ![#3b82f6](https://placehold.co/12x12/3b82f6/3b82f6.png) `#3b82f6` blue    | Free     |
| Prompt     | `text`       | `Sparkles`     | ![#8b5cf6](https://placehold.co/12x12/8b5cf6/8b5cf6.png) `#8b5cf6` purple  | Free     |
| Command    | `text`       | `Terminal`     | ![#f97316](https://placehold.co/12x12/f97316/f97316.png) `#f97316` orange  | Free     |
| Note       | `text`       | `StickyNote`   | ![#fde047](https://placehold.co/12x12/fde047/fde047.png) `#fde047` yellow  | Free     |
| Link       | `url`        | `Link`         | ![#10b981](https://placehold.co/12x12/10b981/10b981.png) `#10b981` emerald | Free     |
| File       | `file`       | `File`         | ![#6b7280](https://placehold.co/12x12/6b7280/6b7280.png) `#6b7280` gray    | **Pro**  |
| Image      | `file`       | `Image`        | ![#ec4899](https://placehold.co/12x12/ec4899/ec4899.png) `#ec4899` pink    | **Pro**  |

- Items are **quick to create and open** in a slide-out **drawer**.
- Type pages use pluralized slugs, e.g. `/items/snippets`, `/items/prompts`.
- Text types use a **Markdown editor** with syntax highlighting.
- File types support **upload** to Cloudflare R2.

### B. Collections

- Users group items into **collections** that can hold **any mix of types**.
- An item can belong to **multiple collections** (many-to-many).
  - e.g. a React snippet in both **"React Patterns"** and **"Interview Prep"**.
- Users can see which collections an item belongs to, and add/remove it from several at once.

**Example collections:**

| Collection        | Typical contents   |
| ----------------- | ------------------ |
| React Patterns    | Snippets, Notes    |
| Context Files     | Files              |
| Python Snippets   | Snippets           |
| Prototype Prompts | Prompts            |

### C. Search

Fast search across:

- 📝 Content
- 🏷️ Tags
- 🔤 Titles
- 🗂️ Types

> Free plan gets basic search. Start with Postgres full-text search (`tsvector` + GIN index); revisit dedicated search later if needed.

### D. Authentication

- 📧 Email / password
- 🐙 GitHub OAuth

### E. Other Features

- ⭐ Favorite collections and items
- 📌 Pin items to top
- 🕒 Recently used items
- 📥 Import code from a file
- ✍️ Markdown editor for text types
- 📤 File upload for file/image types
- 💾 Export data (JSON / ZIP) — **Pro**
- 🌙 Dark mode by default (light mode optional)

### F. AI Features (Pro only)

Powered by **OpenAI `gpt-5-nano`**.

| Feature                 | Description                                            |
| ----------------------- | ------------------------------------------------------ |
| 🏷️ Auto-tag suggestions | Suggest tags based on item content                     |
| 📄 AI Summaries          | Generate short summaries of notes, docs, and files     |
| 💡 Explain This Code     | Plain-English explanation of a snippet or command      |
| ⚡ Prompt Optimizer      | Rewrite and improve saved AI prompts                   |

---

## 🛠️ Tech Stack

| Layer          | Technology                                                                 |
| -------------- | -------------------------------------------------------------------------- |
| Framework      | [Next.js 16](https://nextjs.org/docs) (App Router) + [React 19](https://react.dev) |
| Language       | [TypeScript](https://www.typescriptlang.org/docs/)                         |
| Database       | [Neon](https://neon.tech/docs) (serverless PostgreSQL)                     |
| ORM            | [Prisma 7](https://www.prisma.io/docs) — check latest docs before setup    |
| Auth           | [Auth.js / NextAuth v5](https://authjs.dev) + [Prisma Adapter](https://authjs.dev/getting-started/adapters/prisma) |
| File Storage   | [Cloudflare R2](https://developers.cloudflare.com/r2/) (S3-compatible)     |
| AI             | [OpenAI API](https://platform.openai.com/docs) — `gpt-5-nano`              |
| Styling        | [Tailwind CSS v4](https://tailwindcss.com/docs)                            |
| UI Components  | [shadcn/ui](https://ui.shadcn.com)                                         |
| Icons          | [Lucide](https://lucide.dev/icons)                                         |
| Payments       | [Stripe](https://docs.stripe.com) (Subscriptions + Customer Portal)        |
| Caching        | [Redis](https://redis.io/docs/) — *optional, later* (e.g. Upstash)         |

**Principles**

- One repo, one codebase — minimal overhead.
- SSR pages with dynamic client components where needed.
- API routes / Server Actions for backend work (items, uploads, AI calls, webhooks).

---

## 🏛️ Architecture

```mermaid
flowchart LR
    subgraph Client["🖥️ Browser"]
        UI["Next.js UI<br/>React 19 + shadcn/ui"]
    end

    subgraph Server["⚙️ Next.js 16 Server"]
        RSC["Server Components<br/>(SSR pages)"]
        API["API Routes /<br/>Server Actions"]
        AUTH["Auth.js v5"]
    end

    subgraph Services["☁️ External Services"]
        DB[("Neon<br/>PostgreSQL")]
        R2[("Cloudflare R2<br/>Files & Images")]
        AI["OpenAI<br/>gpt-5-nano"]
        STRIPE["Stripe<br/>Billing"]
        GH["GitHub OAuth"]
        REDIS[("Redis<br/>(optional)")]
    end

    UI --> RSC
    UI --> API
    RSC -->|Prisma| DB
    API -->|Prisma| DB
    API -->|Presigned URLs| R2
    API --> AI
    API --> STRIPE
    STRIPE -->|Webhooks| API
    AUTH --> GH
    AUTH -->|Prisma Adapter| DB
    API -.-> REDIS
```

### File Upload Flow (Pro)

```mermaid
sequenceDiagram
    participant U as User
    participant App as Next.js API
    participant R2 as Cloudflare R2
    participant DB as Neon (Prisma)

    U->>App: Request upload (fileName, size, mime)
    App->>App: Check auth + isPro + size limits
    App-->>U: Presigned PUT URL
    U->>R2: Upload file directly
    U->>App: Confirm upload
    App->>DB: Create Item (contentType = FILE, fileUrl, fileName, fileSize)
    App-->>U: Item created ✅
```

### Subscription Flow

```mermaid
sequenceDiagram
    participant U as User
    participant App as Next.js
    participant S as Stripe
    participant DB as Neon

    U->>App: Click "Upgrade to Pro"
    App->>S: Create Checkout Session
    S-->>U: Stripe Checkout page
    U->>S: Pay
    S->>App: Webhook: checkout.session.completed
    App->>DB: Set isPro, stripeCustomerId, stripeSubscriptionId
    S->>App: Webhook: customer.subscription.deleted
    App->>DB: Set isPro = false
```

---

## 🗄️ Data Model

```mermaid
erDiagram
    USER ||--o{ ITEM : owns
    USER ||--o{ COLLECTION : owns
    USER ||--o{ ITEM_TYPE : "creates (custom)"
    USER ||--o{ TAG : owns
    USER ||--o{ ACCOUNT : has
    USER ||--o{ SESSION : has

    ITEM_TYPE ||--o{ ITEM : categorizes
    ITEM_TYPE ||--o{ COLLECTION : "default type"

    ITEM ||--o{ ITEM_COLLECTION : "belongs to"
    COLLECTION ||--o{ ITEM_COLLECTION : contains

    ITEM }o--o{ TAG : "tagged with"

    USER {
        string id PK
        string email
        boolean isPro
        string stripeCustomerId
        string stripeSubscriptionId
    }
    ITEM {
        string id PK
        string title
        enum contentType
        text content
        string fileUrl
        string url
        boolean isFavorite
        boolean isPinned
        datetime lastUsedAt
    }
    ITEM_TYPE {
        string id PK
        string name
        string icon
        string color
        boolean isSystem
    }
    COLLECTION {
        string id PK
        string name
        boolean isFavorite
        string defaultTypeId FK
    }
    ITEM_COLLECTION {
        string itemId PK
        string collectionId PK
        datetime addedAt
    }
    TAG {
        string id PK
        string name
        string userId FK
    }
```

**Key decisions**

- **System types** have `userId = null` and `isSystem = true`; they are seeded, not user-created.
- **`contentType`** is an enum: `TEXT`, `URL`, `FILE` (the notes listed `text | file`, but links need their own kind).
- **Tags are scoped per user** (`@@unique([userId, name])`) so users don't share or collide on tags.
- **`lastUsedAt`** on Item powers the "Recently used" list.
- **Item ↔ Collection** uses an explicit join table (`ItemCollection`) to track `addedAt`.
- **Item ↔ Tag** uses Prisma's implicit many-to-many (no extra fields needed).

---

## 🧬 Prisma Schema

> ⚠️ Draft only — verify against the [Prisma 7 docs](https://www.prisma.io/docs) (new `prisma-client` generator, `prisma.config.ts`, and [driver adapters](https://www.prisma.io/docs/orm/overview/databases/database-drivers) such as `@prisma/adapter-neon`). Auth models follow the [Auth.js Prisma adapter](https://authjs.dev/getting-started/adapters/prisma) schema.

```prisma
// prisma/schema.prisma

generator client {
  provider = "prisma-client"
  output   = "../src/generated/prisma"
}

datasource db {
  provider = "postgresql"
}

// ─────────────────────────────────────────────
// Enums
// ─────────────────────────────────────────────

enum ContentType {
  TEXT
  URL
  FILE
}

// ─────────────────────────────────────────────
// Auth.js (NextAuth v5) models
// ─────────────────────────────────────────────

model User {
  id                   String    @id @default(cuid())
  name                 String?
  email                String    @unique
  emailVerified        DateTime?
  image                String?
  password             String?   // hashed (bcrypt/argon2) — null for OAuth-only users

  // Billing
  isPro                Boolean   @default(false)
  stripeCustomerId     String?   @unique
  stripeSubscriptionId String?   @unique

  accounts    Account[]
  sessions    Session[]
  items       Item[]
  itemTypes   ItemType[]
  collections Collection[]
  tags        Tag[]

  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}

model Account {
  id                String  @id @default(cuid())
  userId            String
  type              String
  provider          String
  providerAccountId String
  refresh_token     String? @db.Text
  access_token      String? @db.Text
  expires_at        Int?
  token_type        String?
  scope             String?
  id_token          String? @db.Text
  session_state     String?

  user User @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@unique([provider, providerAccountId])
}

model Session {
  id           String   @id @default(cuid())
  sessionToken String   @unique
  userId       String
  expires      DateTime

  user User @relation(fields: [userId], references: [id], onDelete: Cascade)
}

model VerificationToken {
  identifier String
  token      String
  expires    DateTime

  @@unique([identifier, token])
}

// ─────────────────────────────────────────────
// DevStash models
// ─────────────────────────────────────────────

model ItemType {
  id       String  @id @default(cuid())
  name     String  // "snippet", "prompt", ...
  slug     String  // "snippets", "prompts" → /items/snippets
  icon     String  // Lucide icon name, e.g. "Code"
  color    String  // hex, e.g. "#3b82f6"
  isSystem Boolean @default(false)

  userId String? // null for system types
  user   User?   @relation(fields: [userId], references: [id], onDelete: Cascade)

  items              Item[]
  defaultCollections Collection[]

  @@unique([userId, slug])
  @@index([userId])
}

model Item {
  id          String      @id @default(cuid())
  title       String
  description String?
  contentType ContentType @default(TEXT)

  content  String? @db.Text // text content (null for files/links)
  url      String?          // link types
  fileUrl  String?          // R2 key/URL (null for text)
  fileName String?          // original filename
  fileSize Int?             // bytes
  mimeType String?

  language   String?   // optional, for syntax highlighting
  isFavorite Boolean   @default(false)
  isPinned   Boolean   @default(false)
  lastUsedAt DateTime?

  userId String
  user   User   @relation(fields: [userId], references: [id], onDelete: Cascade)

  itemTypeId String
  itemType   ItemType @relation(fields: [itemTypeId], references: [id])

  tags        Tag[]
  collections ItemCollection[]

  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  @@index([userId])
  @@index([userId, itemTypeId])
  @@index([userId, isPinned])
  @@index([userId, lastUsedAt])
}

model Collection {
  id          String  @id @default(cuid())
  name        String
  description String?
  isFavorite  Boolean @default(false)

  userId String
  user   User   @relation(fields: [userId], references: [id], onDelete: Cascade)

  defaultTypeId String?   // used for empty collections
  defaultType   ItemType? @relation(fields: [defaultTypeId], references: [id])

  items ItemCollection[]

  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  @@index([userId])
}

model ItemCollection {
  itemId       String
  collectionId String
  addedAt      DateTime @default(now())

  item       Item       @relation(fields: [itemId], references: [id], onDelete: Cascade)
  collection Collection @relation(fields: [collectionId], references: [id], onDelete: Cascade)

  @@id([itemId, collectionId])
  @@index([collectionId])
}

model Tag {
  id   String @id @default(cuid())
  name String

  userId String
  user   User   @relation(fields: [userId], references: [id], onDelete: Cascade)

  items Item[]

  @@unique([userId, name])
}
```

> **Note:** Postgres treats `NULL`s as distinct in unique constraints, so `@@unique([userId, slug])` won't prevent duplicate *system* types. Enforce system-type uniqueness in the seed script (or a partial unique index in a migration).

### Seed: System Item Types

```ts
// prisma/seed.ts
export const SYSTEM_ITEM_TYPES = [
  { name: "snippet", slug: "snippets", icon: "Code",       color: "#3b82f6" },
  { name: "prompt",  slug: "prompts",  icon: "Sparkles",   color: "#8b5cf6" },
  { name: "command", slug: "commands", icon: "Terminal",   color: "#f97316" },
  { name: "note",    slug: "notes",    icon: "StickyNote", color: "#fde047" },
  { name: "file",    slug: "files",    icon: "File",       color: "#6b7280" }, // Pro
  { name: "image",   slug: "images",   icon: "Image",      color: "#ec4899" }, // Pro
  { name: "link",    slug: "links",    icon: "Link",       color: "#10b981" },
] as const;
```

---

## 🧭 Routing

| Route                     | Purpose                                          |
| ------------------------- | ------------------------------------------------ |
| `/`                       | Marketing / landing page                         |
| `/sign-in`, `/sign-up`    | Authentication                                   |
| `/dashboard`              | Collection cards grid + recent/pinned items      |
| `/items/[type]`           | Items by type, e.g. `/items/snippets`            |
| `/collections`            | All collections                                  |
| `/collections/[id]`       | Single collection's items                        |
| `/favorites`              | Favorited items and collections                  |
| `/search?q=`              | Search results                                   |
| `/settings`               | Profile, theme, billing, export                  |
| `/api/auth/[...nextauth]` | Auth.js handlers                                 |
| `/api/upload`             | Presigned R2 upload URLs                         |
| `/api/ai/*`               | AI endpoints (tags, summary, explain, optimize)  |
| `/api/webhooks/stripe`    | Stripe webhook receiver                          |

> Items open in a **drawer** over the current page rather than a separate route (optionally sync `?item=<id>` to the URL for shareable/deep links).

---

## 💳 Monetization

Freemium model.

| Feature                    | 🆓 Free            | 💎 Pro                    |
| -------------------------- | ------------------ | ------------------------- |
| **Price**                  | $0                 | **$8/mo** or **$72/yr** (save 25%) |
| Items                      | 50 total           | Unlimited                 |
| Collections                | 3                  | Unlimited                 |
| System types               | All except File/Image | All                    |
| File & image uploads       | ❌                 | ✅                        |
| Custom types               | ❌                 | ✅ *(coming later)*       |
| Search                     | Basic              | Basic *(advanced later?)* |
| AI auto-tagging            | ❌                 | ✅                        |
| AI summaries               | ❌                 | ✅                        |
| AI code explanation        | ❌                 | ✅                        |
| AI prompt optimizer        | ❌                 | ✅                        |
| Export (JSON / ZIP)        | ❌                 | ✅                        |
| Priority support           | ❌                 | ✅                        |

> 🚧 **During development:** build the Pro gating foundation (`isPro` checks, limit helpers) but **allow all users to access everything** — e.g. behind a single feature flag like `ENFORCE_PRO_LIMITS=false`.

---

## 🎨 UI / UX

### Design Principles

- Modern, minimal, developer-focused
- **Dark mode by default**, light mode optional
- Clean typography, generous whitespace
- Subtle borders and shadows
- Syntax highlighting for code blocks (e.g. [Shiki](https://shiki.style))
- Inspiration: [Notion](https://notion.so), [Linear](https://linear.app), [Raycast](https://raycast.com)

### Layout

```
┌──────────────────────────────────────────────────────────────────┐
│  🔍 Search…                                   [+ New]   (avatar) │
├──────────────┬───────────────────────────────────────────────────┤
│ ☰ DevStash   │  Collections                                      │
│              │  ┌──────────┐ ┌──────────┐ ┌──────────┐           │
│ TYPES        │  │ React    │ │ Context  │ │ Python   │  ← bg tint│
│  </> Snippets│  │ Patterns │ │ Files    │ │ Snippets │   = most  │
│  ✨ Prompts   │  └──────────┘ └──────────┘ └──────────┘   common  │
│  >_ Commands │                                           type    │
│  🗒 Notes     │  Pinned / Recent Items                            │
│  🔗 Links     │  ┃ useDebounce hook        ┃ ← border color      │
│  📄 Files ⭐  │  ┃ Claude system prompt    ┃   = item type        │
│  🖼 Images ⭐ │  ┃ docker compose up -d    ┃                      │
│              │                                                   │
│ COLLECTIONS  │                           ┌─────────────────────┐ │
│  React…      │                           │  Item Drawer        │ │
│  Python…     │                           │  (opens on click)   │ │
└──────────────┴───────────────────────────┴─────────────────────┘─┘
```

- **Sidebar** (collapsible): item types linking to `/items/[type]`, plus latest collections.
- **Main area**: grid of **collection cards**, background-tinted by the type they hold most of.
- **Item cards**: shown under collections, with a **border color** matching their item type.
- **Item drawer**: quick view/edit without leaving the page.

### Responsive

- Desktop-first, but fully usable on mobile.
- Sidebar becomes a **drawer** on mobile.

### Micro-interactions

- Smooth transitions
- Hover states on cards
- Toast notifications for actions (shadcn [Sonner](https://ui.shadcn.com/docs/components/sonner))
- Loading skeletons

---

## 📏 Development Rules

> ### ⛔ NEVER use `prisma db push` or modify the database structure directly.
>
> All schema changes go through **migrations**:
>
> ```bash
> # Development — create & apply a migration
> npx prisma migrate dev --name <descriptive_name>
>
> # Production — apply pending migrations
> npx prisma migrate deploy
> ```

- Always check the **latest docs** for Prisma 7, Next.js 16, Auth.js v5, and Tailwind v4 — APIs have changed significantly from earlier versions.
- Use TypeScript strictly; no `any` without a reason.
- Keep secrets in environment variables (never commit `.env`).

### Environment Variables (draft)

```bash
# Database
DATABASE_URL=

# Auth.js
AUTH_SECRET=
AUTH_GITHUB_ID=
AUTH_GITHUB_SECRET=

# Cloudflare R2
R2_ACCOUNT_ID=
R2_ACCESS_KEY_ID=
R2_SECRET_ACCESS_KEY=
R2_BUCKET_NAME=
R2_PUBLIC_URL=

# OpenAI
OPENAI_API_KEY=

# Stripe
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=
STRIPE_PRICE_ID_MONTHLY=
STRIPE_PRICE_ID_YEARLY=

# Feature flags
ENFORCE_PRO_LIMITS=false
```

---

## ❓ Open Questions & Notes

Items cleaned up or flagged while reviewing the original notes:

1. **Content kinds** — Notes said `contentType: text | file`, but links are a third kind. Schema uses `TEXT | URL | FILE`.
2. **AI Summaries** — Listed under AI features but missing from the Pro plan list. Added to Pro.
3. **Export** — Listed under general features but also as Pro-only. Treated as **Pro only**.
4. **Tags** — Original `TAG` had no owner. Made **user-scoped** to avoid cross-user collisions.
5. **"Recently used"** — Needs tracking; added `Item.lastUsedAt`. (Alternative: a separate activity log table if richer history is needed.)
6. **Free-plan limits on downgrade** — What happens to a user's 200 items/files if they cancel Pro? (Suggest: read-only beyond limits, no deletion.)
7. **File size limits** — Define max upload size and total storage per Pro user.
8. **Advanced search** — Is "basic search" on Free different from Pro search? Define or remove the distinction.
9. **Custom types** — Pro feature, deferred. Schema already supports it via `ItemType.userId`.
10. **Redis** — Optional; only add if caching/rate-limiting (e.g., AI endpoints) becomes necessary.
11. **AI rate limits** — Even for Pro, consider per-user daily caps to control OpenAI costs.
