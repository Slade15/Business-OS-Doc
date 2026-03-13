# La Bible du BML — Business Modeling Language

> **Version** : 1.0 — 13 mars 2026
> **Statut** : Spécification complète du langage BML tel qu'il doit être une fois entièrement implémenté dans BOS.
> **Audience** : Agents IA, développeurs BOS, architectes système.

---

## Table des matières

1. [Philosophie et principes](#1-philosophie-et-principes)
2. [Syntaxe fondamentale](#2-syntaxe-fondamentale)
3. [Système de types](#3-système-de-types)
4. [Entity](#4-entity)
5. [Enum](#5-enum)
6. [Value Object](#6-value-object)
7. [Signal](#7-signal)
8. [Workflow](#8-workflow)
9. [Rule](#9-rule)
10. [Action](#10-action)
11. [Event](#11-event)
12. [Knowledge](#12-knowledge)
13. [Permission et Rôles](#13-permission-et-rôles)
14. [Test](#14-test)
15. [Alert](#15-alert)
16. [Langage d'expressions](#16-langage-dexpressions)
17. [Annotations](#17-annotations)
18. [Modularité](#18-modularité)
19. [CRUD auto-généré](#19-crud-auto-généré)
20. [Grammaire formelle](#20-grammaire-formelle)
21. [Codes d'erreur du compilateur](#21-codes-derreur-du-compilateur)
22. [Artefact compilé](#22-artefact-compilé)
23. [GAP ANALYSIS — Ce qui n'est PAS encore implémenté dans BOS](#23-gap-analysis)

---

## 1. Philosophie et principes

Le BML est un **langage déclaratif** conçu pour décrire l'intégralité d'un business de manière structurée, typée et compilable. Il repose sur les principes suivants :

- **Tout est déclaratif** — Pas de code impératif. On décrit le QUOI, pas le COMMENT.
- **Écrit par l'IA, validé par l'humain** — Le BML est généré par un Agent IA. L'humain valide via une vue métier générée automatiquement par le compilateur.
- **Compilable** — Chaque fichier `.bml` est lexé, parsé, analysé sémantiquement et compilé en un artefact exécutable (`BusinessArtefact`).
- **Déterministe** — Les rules, permissions et workflows produisent toujours le même résultat pour les mêmes entrées.
- **10 concepts suffisent** — Entity, Signal, Workflow, Rule, Action, Event, Knowledge, Permission, Test, Alert.

---

## 2. Syntaxe fondamentale

### Style

Le BML utilise un style **C-like avec accolades** :

```bml
concept NomDuConcept {
    propriété: valeur
    champ: type @annotation
}
```

- Délimitation explicite des blocs `{ }`
- Parsing robuste et non ambigu
- Génération fiable par les LLM
- Familier pour la lecture humaine

### Commentaires

```bml
// Commentaire sur une ligne

/* Commentaire
   sur plusieurs
   lignes */
```

- Les commentaires de ligne commencent par `//` et vont jusqu'à la fin de la ligne
- Les commentaires de bloc `/* */` peuvent s'étendre sur plusieurs lignes
- Les commentaires de bloc **ne sont pas imbriquables**

### Identifiants

- Commencent par une lettre (`a-z`, `A-Z`) ou un underscore (`_`)
- Suivis de lettres, chiffres (`0-9`) ou underscores
- **Case-sensitive** — `Customer` ≠ `customer`
- Convention : **PascalCase** pour les noms de concepts, **snake_case** pour les champs

### Littéraux

| Type | Exemples | Notes |
|------|----------|-------|
| String | `"Hello world"`, `"C'est \"ok\""` | Supporte `\n`, `\t`, `\r`, `\"`, `\\` |
| Entier | `0`, `42`, `1000` | Pas de séparateur de milliers |
| Décimal | `3.14`, `0.5`, `99.95` | Un seul point décimal |
| Booléen | `true`, `false` | Mots-clés réservés |

### Ponctuation et symboles

| Symbole | Nom | Usage |
|---------|-----|-------|
| `{ }` | Accolades | Délimiteurs de bloc |
| `( )` | Parenthèses | Paramètres, groupement d'expressions |
| `[ ]` | Crochets | Listes, ranges |
| `:` | Deux-points | Séparateur type/valeur |
| `;` | Point-virgule | (Réservé) |
| `,` | Virgule | Séparateur de listes |
| `.` | Point | Accès membre, noms qualifiés |
| `@` | Arobase | Préfixe d'annotation |
| `$` | Dollar | Référence au contexte racine |
| `->` | Flèche | Mapping (mocks) |

---

## 3. Système de types

### Types primitifs

| Type | Description | Exemple de valeur | SQL généré |
|------|-------------|-------------------|------------|
| `string` | Chaîne de caractères | `"Hello"` | `TEXT` |
| `int` | Nombre entier | `42` | `INTEGER` |
| `decimal` | Nombre décimal | `99.95` | `NUMERIC` |
| `bool` | Booléen | `true` / `false` | `BOOLEAN` |
| `uuid` | Identifiant unique | auto-généré | `UUID` |
| `date` | Date | `2026-03-13` | `DATE` |
| `datetime` | Date et heure | `2026-03-13T14:32:01Z` | `TIMESTAMPTZ` |
| `duration` | Durée | `30d`, `12h`, `45m` | `INTERVAL` |
| `email` | Format email validé | `user@example.com` | `TEXT` |
| `url` | Format URL validé | `https://...` | `TEXT` |
| `phone` | Format téléphone validé | `+33612345678` | `TEXT` |
| `money` | Montant monétaire | `99.95` | `NUMERIC` |
| `text` | Texte long | `"..."` | `TEXT` |
| `float` | Flottant | `3.14` | `TEXT`* |
| `long` | Entier long | `9999999999` | `TEXT`* |
| `byte` | Octet | `0xFF` | `TEXT`* |

> \* Les types `float`, `long`, `byte` sont reconnus mais mappés à `TEXT` en SQL (mapping à affiner).

### Types composites

```bml
Order[]                    // Liste typée
Money                      // Value object
Address?                   // Type optionnel (nullable)
map<string, decimal>       // Dictionnaire typé
List<Order>                // Liste générique
set<string>                // Ensemble (pas de doublons)
```

### Optionalité (nullable)

Le suffixe `?` rend un type optionnel :

```bml
entity Customer {
    primary_address: Address?    // peut être null
    phone: phone?                // peut être null
    email: email                 // obligatoire (non-null)
}
```

---

## 4. Entity

Objet métier avec identité, champs, relations et champs calculés. C'est le concept fondamental de BML.

### Syntaxe complète

```bml
entity NomEntité {
    // Champs avec types et annotations
    id: uuid
    nom_champ: type @annotation1 @annotation2

    // Relations
    enfants: AutreEntité[] @relation(owner)
    référence: AutreEntité @relation(ref)
    référence_nullable: AutreEntité? @relation(ref)

    // Champs calculés (non stockés, évalués à la demande)
    computed nom_calculé: expression

    // CRUD auto-généré (optionnel)
    crud: [create, read, update, delete, list]
}
```

### Exemple complet

```bml
entity Customer {
    id: uuid
    name: string @required
    email: email @unique
    segment: CustomerSegment
    credit_limit: decimal @default(0)

    // Relations
    orders: Order[] @relation(owner)
    addresses: Address[] @relation(owner)
    primary_address: Address? @relation(ref)

    // Champs calculés
    computed total_spent: sum(orders.total)
    computed order_count: count(orders)
    computed is_vip: total_spent > 50000
}

entity Order {
    id: uuid
    customer: Customer @relation(ref)
    status: OrderStatus
    total: Money
    created_at: datetime @default(now)
    items: OrderItem[] @relation(owner)

    computed item_count: count(items)
}

entity OrderItem {
    id: uuid
    order: Order @relation(ref)
    product: Product @relation(ref)
    quantity: int @required
    unit_price: decimal @required

    computed line_total: quantity * unit_price
}
```

### Relations

| Annotation | Signification | Comportement |
|------------|---------------|-------------|
| `@relation(owner)` | Possède les enfants | Delete cascade, lifecycle lié |
| `@relation(ref)` | Référence simple | Pas de cascade, lien logique |

Le compilateur vérifie :
- Que chaque `@relation(ref)` pointe vers une entity existante
- Que les relations `owner` ne créent pas de cycles (détection BML-S004)
- Seuls `owner` et `ref` sont des arguments valides (BML-S006)

### Champs calculés

Les champs `computed` ne sont pas stockés en base. Ils sont évalués à la demande.

```bml
computed total_spent: sum(orders.total)
computed is_premium: total_spent > 10000
computed full_name: first_name + " " + last_name
```

### Migration SQL générée

Pour chaque entity, le compilateur génère automatiquement :

```sql
CREATE TABLE IF NOT EXISTS customer (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT NOT NULL,           -- @required → NOT NULL
    email TEXT UNIQUE,            -- @unique → UNIQUE
    segment TEXT,
    credit_limit NUMERIC,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

- Les champs `@relation` sont exclus de la table (gérés séparément)
- Les champs `computed` sont exclus de la table
- `id`, `created_at`, `updated_at` sont ajoutés automatiquement

---

## 5. Enum

Énumération de valeurs nommées. Utilisé pour les champs à valeurs restreintes.

### Syntaxe

```bml
enum NomEnum {
    Valeur1
    Valeur2
    Valeur3
}
```

### Exemples

```bml
enum CustomerSegment {
    Standard
    Premium
    VIP
}

enum OrderStatus {
    Pending
    Confirmed
    Shipped
    Delivered
    Cancelled
}

enum Priority {
    Low
    Medium
    High
    Critical
}
```

### Utilisation

```bml
entity Task {
    status: TaskStatus           // référence à l'enum
    priority: Priority
}

rule ValidTransition {
    condition:
        task.status == TaskStatus.Draft      // accès via Enum.Valeur
        and signal.input.to == TaskStatus.Todo
}
```

---

## 6. Value Object

Structure réutilisable sans identité propre. Pas d'`id`, pas stocké seul en base. Peut inclure des contraintes de validation.

### Syntaxe

```bml
value NomValueObject {
    champ1: type
    champ2: type

    constraint:
        expression_de_validation
}
```

### Exemples

```bml
value Money {
    amount: decimal
    currency: string

    constraint:
        amount >= 0
        length(currency) == 3
}

value Address {
    street: string
    city: string
    zip: string
    country: string
}

value DateRange {
    start: datetime
    end: datetime

    constraint:
        end > start
}
```

### Utilisation dans une entity

```bml
entity Order {
    total: Money
    shipping_address: Address
    delivery_window: DateRange?
}
```

---

## 7. Signal

Tout ce qui **entre** dans le système. Chaque signal a une source, une authentification, des permissions, un payload typé, et déclenche un workflow.

### Syntaxe complète

```bml
signal NomSignal {
    source: api | webhook | cron | queue | event | mcp
    auth: required | none | system
    schedule: "expression_cron"     // pour source: cron
    listen: NomÉvénement            // pour source: event

    permissions:
        NomPermission1
        NomPermission2

    input:
        champ1: type
        champ2: type

    workflow: NomWorkflow
}
```

### Sources supportées

| Source | Description | Auth typique | Champs spécifiques |
|--------|-------------|-------------|-------------------|
| `api` | Appel REST / gRPC / WebSocket | `required` | `method`, `path` |
| `webhook` | Callback depuis système externe | `system` | — |
| `cron` | Planification temporelle | `system` | `schedule` |
| `queue` | Message depuis message queue | `system` | — |
| `event` | Événement interne BOS | `system` | `listen` |
| `mcp` | Appel via Model Context Protocol | `required` | — |

### Exemples par source

```bml
// Signal API (le plus courant)
signal CreateOrder {
    source: api
    method: POST
    path: "/api/orders"
    auth: required

    permissions:
        CreateOrder

    input:
        customer_id: uuid
        items: OrderItemInput[]

    workflow: OrderCreation
}

// Signal Cron
signal DailyInventoryCheck {
    source: cron
    auth: system
    schedule: "0 6 * * *"

    workflow: InventoryAudit
}

// Signal Webhook
signal PaymentReceived {
    source: webhook
    auth: system

    input:
        order_id: uuid
        amount: decimal
        provider: string

    workflow: PaymentReconciliation
}

// Signal Event (souscription)
signal OnOrderCreated {
    source: event
    auth: system
    listen: OrderCreated

    workflow: PostOrderProcessing
}

// Signal MCP
signal AnalyzeCustomer {
    source: mcp
    auth: required

    input:
        customer_id: uuid

    workflow: CustomerAnalysis
}
```

### Route générée

Pour les signaux avec `source: api`, le compilateur génère automatiquement un `RouteMapping` :

| Signal | Route générée |
|--------|---------------|
| `CreateOrder` (method: POST, path: /api/orders) | `POST /api/orders → OrderCreation` |
| `GetOrder` (method: GET) | `GET /api/getorder → GetOrder` |

Si `method` n'est pas spécifié, défaut = `POST`.
Si `path` n'est pas spécifié, défaut = `/api/{signal_name_lowercase}`.

---

## 8. Workflow

Processus métier. Décrit les étapes d'exécution avec contrôle de flux, parallélisme, compensation et sous-workflows.

### Syntaxe complète

```bml
workflow NomWorkflow {
    // Métadonnées
    trigger: NomSignal              // signal/event déclencheur
    lock: NomEntité                 // verrou distribué

    // Entrées et contexte
    input:
        champ1: type
        champ2: type

    context:
        variable: TypeEntité

    // Étapes d'exécution
    steps:
        // ... séquence d'étapes

    // Compensation (rollback si échec)
    compensation:
        // ... étapes de rollback
}
```

### Structures de contrôle de flux

#### `check` — Évaluer une règle

```bml
check CreditLimitOk
// Stop et erreur si la rule retourne false
```

#### `action` — Exécuter une action

```bml
action Order.Create
action database.insert {
    entity: Customer
}
action SendConfirmationEmail
```

#### `emit` — Émettre un événement

```bml
emit OrderCreated
// Les signaux avec source: event qui listen OrderCreated seront déclenchés
```

#### `resolve` — Charger une entité dans le contexte

```bml
resolve customer from Customer
    where id == signal.input.customer_id
// La variable `customer` est maintenant disponible dans le contexte
```

#### `if / else` — Branchement conditionnel

```bml
if customer.segment == CustomerSegment.VIP {
    action ApplyVIPDiscount
    action NotifyVIPManager
}

if order.total.amount > 10000 {
    action RequireManualApproval
    wait ManualApprovalReceived
} else {
    action AutoApproveOrder
}
```

#### `parallel` — Exécution parallèle

```bml
parallel {
    action SendConfirmationEmail
    action UpdateInventory
    action NotifyCRM
}
// Toutes les actions doivent réussir. Si une échoue, toutes échouent.
```

#### `foreach` — Itération

```bml
foreach item in order.items {
    action ReserveStock(item)
}
```

#### `wait` — Attendre un signal externe

```bml
wait ManualApprovalReceived
// Le workflow se met en pause jusqu'à réception du signal
// Utilisé pour les workflows longue durée (human-in-the-loop)
```

#### `retry` — Réessayer une action

```bml
retry action SendEmail 3 delay 5m
// Réessaye jusqu'à 3 fois avec un délai de 5 minutes entre chaque tentative
```

#### `call` — Appeler un sous-workflow

```bml
call PaymentProcessing
// Exécute le workflow PaymentProcessing de manière synchrone
```

#### `compensation` — Rollback en cas d'échec

```bml
compensation:
    action Order.Cancel
    action RestoreStock
    action RefundPayment
// Exécuté automatiquement si le workflow échoue après des effets de bord
```

### Exemple complet

```bml
workflow OrderCreation {
    input:
        customer_id: uuid
        items: OrderItemInput[]

    context:
        customer: Customer
        order: Order

    steps:
        // Charger le contexte
        resolve customer from Customer
            where id == signal.input.customer_id

        // Vérifications
        check CustomerExists
        check CreditLimitOk
        check AllItemsInStock

        // Création
        action Order.Create

        // Branchement conditionnel
        if customer.segment == CustomerSegment.VIP {
            action ApplyVIPDiscount
            action NotifyVIPManager
        }

        if order.total.amount > 10000 {
            action RequireManualApproval
            wait ManualApprovalReceived
        } else {
            action AutoApproveOrder
        }

        // Exécution parallèle
        parallel {
            action SendConfirmationEmail
            action UpdateInventory
            action NotifyCRM
        }

        // Itération
        foreach item in order.items {
            action ReserveStock(item)
        }

        // Événement
        emit OrderCreated

    // Compensation
    compensation:
        action Order.Cancel
        action RestoreStock
        action RefundPayment
}
```

---

## 9. Rule

Condition de validation ou de calcul. Compilée en prédicat déterministe exécutable.

### Rule de validation (bloque si faux)

```bml
rule CreditLimitOk {
    condition:
        customer.credit_limit >= order.total

    error: "Credit limit exceeded"
}

rule OrderNotTooOld {
    condition:
        days_between(order.created_at, now()) <= 30

    error: "Order is too old to modify"
}

rule AllItemsInStock {
    condition:
        all(order.items, item.product.stock >= item.quantity)

    error: "Some items are out of stock"
}
```

### Rule de calcul (retourne un résultat)

```bml
rule VIPDiscount {
    condition:
        customer.segment == CustomerSegment.VIP
        and order.total.amount > 1000

    result:
        discount: 0.15
}

rule ShippingCost {
    condition:
        order.total.amount > 500

    result:
        shipping: 0

    otherwise:
        shipping: 9.99
}
```

### Propriétés compilées

| Propriété | Description | Défaut |
|-----------|-------------|--------|
| `condition` | Expression booléenne évaluée | — |
| `error` | Message si la condition est fausse | — |
| `result` | Valeurs retournées si la condition est vraie | — |
| `otherwise` | Valeurs retournées si la condition est fausse | — |
| `hit_policy` | Politique d'évaluation | `first_match` |

---

## 10. Action

Interaction avec les systèmes externes via des **drivers** plugins. Les actions sont les bras du système.

### Syntaxe

```bml
action NomAction {
    driver: nom_driver
    entity: NomEntité           // pour les drivers database.*
    params:
        paramètre1: valeur
        paramètre2: valeur
}

// Ou avec nom qualifié
action Entity.Opération {
    driver: database.insert
    entity: Entity
}

// Avec paramètre
action ReserveStock(item: OrderItem) {
    driver: database.update
    entity: Product
    params:
        where: id == item.product.id
        set:
            stock: product.stock - item.quantity
}
```

### Drivers built-in

| Driver | Description | Paramètres principaux |
|--------|-------------|----------------------|
| `database.insert` | Insertion en base | `entity` |
| `database.update` | Mise à jour en base | `entity`, `where`, `set` |
| `database.delete` | Suppression en base | `entity`, `where` |
| `database.query` | Requête en base | `entity`, `where` |
| `database.upsert` | Insert ou update | `entity` |
| `http.call` | Appel HTTP externe | `method`, `url`, `body`, `headers` |
| `queue.publish` | Publication dans une queue | `queue`, `payload` |
| `queue.consume` | Consommation depuis une queue | `queue` |
| `file.write` | Écriture fichier | `path`, `content` |
| `file.read` | Lecture fichier | `path` |
| `file.delete` | Suppression fichier | `path` |
| `email.send` | Envoi d'email | `to`, `template`, `data` |
| `mcp.call` | Appel via Model Context Protocol | `tool`, `params` |
| `log` | Journalisation | `level`, `message` |
| `event` | Émission d'événement | `name`, `payload` |

Les préfixes `database`, `http`, `email`, `queue`, `log`, `event`, `file`, `mcp` sont reconnus comme des drivers built-in par le compilateur.

### Exemples

```bml
action SendConfirmationEmail {
    driver: email.send
    params:
        to: customer.email
        template: "order-confirmation"
        data: order
}

action NotifyCRM {
    driver: http.call
    params:
        method: POST
        url: "https://crm.acme.com/api/events"
        body:
            event: "new_order"
            customer_id: customer.id
            order_id: order.id
}

action PublishOrderEvent {
    driver: queue.publish
    params:
        queue: "orders"
        payload: order
}
```

---

## 11. Event

Communication interne. Les événements sont émis par les workflows et peuvent déclencher d'autres workflows via des signaux `source: event`.

### Syntaxe

```bml
event NomÉvénement {
    payload:
        champ1: type
        champ2: type
}
```

### Exemples

```bml
event OrderCreated {
    payload:
        order_id: uuid
        customer_id: uuid
        total: Money
}

event PaymentConfirmed {
    payload:
        order_id: uuid
        amount: decimal
        provider: string
}

event StockLow {
    payload:
        product_id: uuid
        current_stock: int
        threshold: int
}
```

### Souscription

Pour réagir à un événement, créer un signal avec `source: event` :

```bml
signal OnStockLow {
    source: event
    auth: system
    listen: StockLow

    workflow: StockReplenishment
}
```

---

## 12. Knowledge

Mémoire métier consommée par l'Agent IA au design time. Les knowledge ne sont **pas exécutées** au runtime — elles servent de contexte pour les décisions de l'IA lors de la génération de BML.

### Types de knowledge

#### Domain — Connaissance métier

```bml
knowledge domain CustomerSegmentation {
    description:
        "Les clients sont segmentés en 3 niveaux :
         Standard, Premium (CA > 10k/an), VIP (CA > 50k/an).
         Le segment détermine les remises applicables
         et le niveau de support."

    related: Customer, Order
    tags: pricing, support, segmentation
}
```

#### Decision — Décision architecturale ou métier

```bml
knowledge decision WhyNoAutoRefund {
    date: 2026-02-15
    context:
        "Les remboursements automatiques causaient
         des fraudes sur les comptes revendeurs."

    decision:
        "Tout remboursement > 500€ nécessite
         validation manuelle du finance team."

    related_rules: RefundPolicy, ManualApproval
    status: active
}
```

#### Context — Contexte réglementaire ou technique

```bml
knowledge context FrenchVATRules {
    description:
        "TVA standard 20%, réduite 5.5% alimentaire,
         10% restauration. DOM-TOM : octroi de mer."

    regulatory: true
    jurisdiction: FR
    related: Invoice, TaxCalculation
}
```

#### Antipattern — Ce qu'il ne faut PAS faire

```bml
knowledge antipattern NeverAutoDeleteCustomer {
    severity: critical
    description:
        "Ne JAMAIS supprimer un customer même inactif.
         Désactiver uniquement. Raison : obligations
         légales de conservation 10 ans."

    prevents: Customer.Delete
    related_rules: CustomerDeactivation
}
```

### Propriétés compilées

| Propriété | Description | Défaut |
|-----------|-------------|--------|
| `type` | Type de knowledge (domain, decision, context, antipattern) | `domain` |

---

## 13. Permission et Rôles

Contrôle d'accès. Les permissions sont compilées en prédicats déterministes et exécutées avant tout workflow.

### Rôles

```bml
role customer {
    description: "Client authentifié"
}

role manager {
    description: "Responsable commercial"
    inherits: customer
}

role admin {
    description: "Administrateur"
    inherits: manager
}
```

### Permissions sur entités

```bml
permission ViewOwnOrders {
    role: customer
    entity: Order
    access: read

    constraint:
        order.customer_id == signal.auth.user_id
}

permission ViewAllOrders {
    role: admin
    entity: Order
    access: read
}

permission ManageCustomers {
    role: admin
    entity: Customer
    access: read, update
}
```

### Permissions sur signaux

```bml
permission CustomerSignals {
    role: customer
    access: signal

    signals:
        CreateOrder
        CancelOwnOrder
        ViewOwnOrders
}

permission AdminSignals {
    role: admin
    access: signal

    signals:
        ViewAllOrders
        RefundOrder
        ManageCustomers
}
```

### Valeurs d'accès valides

| Valeur | Description |
|--------|-------------|
| `read` | Lecture |
| `write` | Écriture / Création |
| `update` | Mise à jour |
| `delete` | Suppression |
| `all` | Tous les accès |
| `execute` | Exécution |
| `signal` | Accès aux signaux |

### Validation du compilateur

- **PERM001** : Le nom de la permission ne peut pas être vide
- **PERM002** : L'entity référencée doit exister
- **PERM003** : La valeur d'accès doit être dans la liste autorisée
- **PERM004** (warning) : Chaque permission devrait définir un `role`

---

## 14. Test

Les tests sont des constructions BML de premier ordre. Ils vérifient les rules, permissions et workflows.

### Syntaxe complète

```bml
test NomTest {
    // Données de contexte pré-remplies
    given {
        entity NomEntité {
            champ1: valeur1
            champ2: valeur2
        }
        entity AutreEntité {
            champ1: valeur1
        }
    }

    // Signal à envoyer
    signal NomSignal {
        champ1: valeur1
        champ2: valeur2
    }

    // Identité simulée
    auth {
        user_id: "user-1"
        role: "admin"
    }

    // Résultats simulés des drivers
    mock {
        driver.opération -> {
            champ1: valeur1
        }
    }

    // Résultat attendu
    expect {
        entity NomEntité {
            champ: valeur_attendue
        }
        signal NomSignal {
            champ: valeur_attendue
        }
    }
}
```

### Blocs de test

| Bloc | Description | Obligatoire |
|------|-------------|-------------|
| `given` | Données de contexte (entities pré-remplies) | Non |
| `signal` | Signal à envoyer (test de workflow) | Non |
| `auth` | Identité simulée (test de permission) | Non |
| `mock` | Résultats simulés des drivers | Non |
| `expect` | Résultat attendu | Non |
| `check` | Rule à tester (test unitaire de rule) | Non |

### Exemples par type

#### Test de rule

```bml
test CreditLimitOk_Passes {
    given {
        entity Customer { id: "cust-1", credit_limit: 10000 }
        entity Order { total: 5000, customer: "cust-1" }
    }

    check: CreditLimitOk
    expect: pass
}
```

#### Test de workflow

```bml
test OrderCreation_HappyPath {
    given {
        entity Customer {
            id: "cust-1"
            credit_limit: 10000
            segment: "VIP"
        }
    }

    signal CreateOrder {
        customer_id: "cust-1"
        items: [{ product_id: "prod-1", quantity: 2 }]
    }

    mock {
        database.insert -> { success: true, data: { id: "order-1" } }
    }

    expect {
        entity Order { status: "Pending" }
    }
}
```

#### Test de permission

```bml
test CustomerCannotViewOthersOrders {
    auth {
        user_id: "user-1"
        role: "customer"
    }

    signal ViewOrders {
        customer_id: "user-2"
    }

    expect {
        signal ViewOrders { status: "REJECTED", error_code: 403 }
    }
}
```

### Validation du compilateur

- **BML-T001** : Entity référencée dans `given` ou `expect` doit exister
- **BML-T002** : Signal référencé doit exister

---

## 15. Alert

Surveillance des métriques runtime. Les alertes sont compilées et évaluées par le système d'observabilité.

### Syntaxe

```bml
alert NomAlerte {
    metric: nom.de.la.métrique
    condition:
        expression_de_condition
        window: durée

    severity: warning | critical
    notify: équipe | [équipe1, équipe2]
    message: "Description en langage naturel"
}
```

### Exemples

```bml
alert HighRejectionRate {
    metric: bos.workflows.completed
    condition:
        rate(status == "REJECTED") > 0.2
        window: 5m

    severity: warning
    notify: ops_team
    message: "Plus de 20% des commandes sont rejetées"
}

alert RevenueDropped {
    metric: bos.business.orders.total_amount
    condition:
        rate() < avg(7d) * 0.5
        window: 1h

    severity: critical
    notify: [ops_team, business_team]
    message: "Revenue horaire < 50% de la moyenne 7 jours"
}
```

### Champs

| Champ | Description | Obligatoire |
|-------|-------------|-------------|
| `metric` | Métrique à surveiller | Oui |
| `condition` | Expression + fenêtre temporelle | Oui |
| `severity` | `warning` ou `critical` | Oui |
| `notify` | Équipe(s) à notifier | Oui |
| `message` | Message en langage naturel | Oui |

---

## 16. Langage d'expressions

Utilisé dans les rules, les conditions de workflow, les champs `computed`, les contraintes de permission et les contraintes de value objects.

### Opérateurs

#### Priorité (de la plus basse à la plus haute)

| Priorité | Opérateur | Description |
|----------|-----------|-------------|
| 1 | `\|\|` / `or` | OU logique |
| 2 | `&&` / `and` | ET logique |
| 3 | `==` `!=` `<` `>` `<=` `>=` `in` | Comparaison |
| 4 | `+` `-` | Addition, soustraction |
| 5 | `*` `/` | Multiplication, division |
| 6 | `!` / `not`, `-` (unaire) | Négation logique, moins unaire |
| 7 | `.` (accès membre) | Accès aux propriétés |

### Accès aux données

```bml
customer.name                    // champ direct
order.customer.segment           // navigation de relation
order.items[0].unit_price        // accès par index
signal.input.customer_id         // données du signal
signal.auth.user_id              // identité authentifiée
signal.auth.role                 // rôle de l'utilisateur
$.signal.amount                  // $ = référence au contexte racine
```

### Ranges (intervalles)

Syntaxe mathématique avec crochets inclusifs/exclusifs :

```bml
x in [1..10]       // 1 ≤ x ≤ 10 (les deux bornes incluses)
x in ]0..100[      // 0 < x < 100 (les deux bornes exclues)
x in [0..100[      // 0 ≤ x < 100 (borne basse incluse, haute exclue)
x in ]0..100]      // 0 < x ≤ 100 (borne basse exclue, haute incluse)
```

### Fonctions built-in

#### Agrégation

| Fonction | Description | Exemple |
|----------|-------------|---------|
| `sum(expr)` | Somme | `sum(order.items.line_total)` |
| `count(expr)` | Comptage | `count(customer.orders)` |
| `avg(expr)` | Moyenne | `avg(customer.orders.total.amount)` |
| `min(expr)` | Minimum | `min(prices)` |
| `max(expr)` | Maximum | `max(prices)` |

#### String

| Fonction | Description | Exemple |
|----------|-------------|---------|
| `contains(str, sub)` | Contient | `contains(name, "Corp")` |
| `starts_with(str, prefix)` | Commence par | `starts_with(email, "admin")` |
| `ends_with(str, suffix)` | Finit par | `ends_with(email, ".com")` |
| `to_lower(str)` | Minuscules | `to_lower(name)` |
| `to_upper(str)` | Majuscules | `to_upper(name)` |
| `length(str)` | Longueur | `length(name)` |

#### Date

| Fonction | Description | Exemple |
|----------|-------------|---------|
| `now()` | Date/heure actuelle | `now()` |
| `today()` | Date du jour | `today()` |
| `days_between(d1, d2)` | Jours entre deux dates | `days_between(order.created_at, now())` |
| `date_add(date, dur)` | Ajouter une durée | `date_add(date, 30d)` |
| `date_sub(date, dur)` | Soustraire une durée | `date_sub(date, 7d)` |

#### Collections

| Fonction | Description | Exemple |
|----------|-------------|---------|
| `any(list, pred)` | Au moins un élément | `any(order.items, item.qty > 10)` |
| `all(list, pred)` | Tous les éléments | `all(order.items, item.price > 0)` |
| `filter(list, pred)` | Filtrer | `filter(orders, order.status == "Pending")` |
| `exists(list)` | Non vide | `exists(customer.orders)` |
| `is_empty(list)` | Vide | `is_empty(customer.orders)` |
| `first(list)` | Premier élément | `first(customer.orders)` |
| `last(list)` | Dernier élément | `last(customer.orders)` |
| `sort(list, key)` | Trier | `sort(orders, order.created_at)` |

#### Null handling

| Fonction | Description | Exemple |
|----------|-------------|---------|
| `is_null(field)` | Est null | `is_null(customer.phone)` |
| `coalesce(field, default)` | Valeur par défaut si null | `coalesce(phone, "N/A")` |

---

## 17. Annotations

Les annotations modifient le comportement des champs. Elles sont préfixées par `@`.

### Annotations supportées

| Annotation | Description | Usage |
|------------|-------------|-------|
| `@required` | Champ obligatoire (NOT NULL en SQL) | `name: string @required` |
| `@unique` | Valeur unique (UNIQUE en SQL) | `email: email @unique` |
| `@default(valeur)` | Valeur par défaut | `created_at: datetime @default(now)` |
| `@relation(type)` | Relation entre entités | `orders: Order[] @relation(owner)` |

### Combinaisons

```bml
entity Customer {
    email: email @required @unique
    created_at: datetime @required @default(now)
    orders: Order[] @relation(owner)
}
```

---

## 18. Modularité

### Namespaces

```bml
namespace com.acme.sales
```

Organise les concepts par domaine métier.

### Imports

```bml
// Import spécifique
import com.acme.customers.Customer
import com.acme.inventory.Product

// Import d'un namespace complet
import com.acme.customers.*
```

### Organisation des fichiers

Convention recommandée pour les fichiers `.bml` :

```
business/
├── entities/
│   ├── customer.bml
│   ├── order.bml
│   └── enums.bml
├── signals/
│   └── order-signals.bml
├── workflows/
│   └── order-workflows.bml
├── rules/
│   └── order-rules.bml
├── events/
│   └── order-events.bml
├── permissions/
│   └── roles.bml
├── knowledge/
│   └── domain.bml
└── tests/
    └── order-tests.bml
```

---

## 19. CRUD auto-généré

Le compilateur peut auto-générer les signaux, workflows et routes CRUD pour une entity.

### Activation

```bml
entity Task {
    id: uuid
    title: string @required
    status: TaskStatus

    crud: [create, read, update, delete, list]
}
```

### Opérations générées

Pour `crud: [create, read, update, delete, list]` sur l'entity `Task` :

| Opération | Signal généré | Workflow généré | Route |
|-----------|--------------|-----------------|-------|
| `create` | `TaskCreate` | `TaskCreateWorkflow` | `POST /task` |
| `read` | `TaskRead` | `TaskReadWorkflow` | `GET /task/{id}` |
| `update` | `TaskUpdate` | `TaskUpdateWorkflow` | `PUT /task/{id}` |
| `delete` | `TaskDelete` | `TaskDeleteWorkflow` | `DELETE /task/{id}` |
| `list` | `TaskList` | `TaskListWorkflow` | `GET /task` |

Si le champ `crud` est absent ou vide, les 5 opérations sont générées par défaut.

### Payload généré

- **create / update** : Tous les champs de l'entity sauf `id` et `crud`
- **read / delete / list** : Payload vide

---

## 20. Grammaire formelle

```ebnf
Program         ::= Block*

Block           ::= EntityBlock | SignalBlock | WorkflowBlock | RuleBlock
                   | ActionBlock | EventBlock | KnowledgeBlock | PermissionBlock
                   | TestBlock | EnumBlock | ValueBlock | RoleBlock | AlertBlock

EntityBlock     ::= 'entity' Identifier '{' (Field | ComputedField)* '}'
EnumBlock       ::= 'enum' Identifier '{' Identifier* '}'
ValueBlock      ::= 'value' Identifier '{' Field* ConstraintBlock? '}'
RoleBlock       ::= 'role' Identifier '{' Field* '}'
AlertBlock      ::= 'alert' Identifier '{' Field* '}'

SignalBlock     ::= 'signal' Identifier '{'
                      MetaField*
                      ('payload' '{' Field* '}')?
                    '}'

WorkflowBlock   ::= 'workflow' Identifier '{'
                      ('trigger' ':' Identifier)?
                      ('lock' ':' Identifier)?
                      ('input' ':' Field*)?
                      ('context' ':' Field*)?
                      ('steps' ':' Step*)?
                      ('compensation' ':' '{' Step* '}')?
                    '}'

Step            ::= 'check' Identifier
                  | 'action' DottedName ('{' Field* '}')?
                  | 'emit' Identifier
                  | 'resolve' Identifier 'from' Identifier ('where' Expression)?
                  | 'if' Expression '{' Step* '}' ('else' '{' Step* '}')?
                  | 'parallel' '{' Step* '}'
                  | 'foreach' Identifier 'in' Identifier '{' Step* '}'
                  | 'wait' Identifier
                  | 'call' Identifier
                  | 'retry' Step IntLiteral 'delay' Identifier

RuleBlock       ::= 'rule' Identifier '{' Field* '}'
ActionBlock     ::= 'action' DottedName '{' Field* '}'
EventBlock      ::= 'event' Identifier '{' Field* '}'
KnowledgeBlock  ::= 'knowledge' Identifier? Identifier '{' Field* '}'
PermissionBlock ::= 'permission' Identifier '{' Field* '}'
TestBlock       ::= 'test' Identifier '{' TestSection* '}'

TestSection     ::= GivenBlock | TestSignalBlock | AuthBlock
                  | MockBlock | ExpectBlock

GivenBlock      ::= 'given' '{' ('entity' Identifier '{' Field* '}')* '}'
TestSignalBlock ::= 'signal' Identifier ('{' Field* '}')?
AuthBlock       ::= 'auth' '{' Field* '}'
MockBlock       ::= 'mock' '{' (DottedName '->' '{' Field* '}')* '}'
ExpectBlock     ::= 'expect' '{' (Identifier Identifier '{' Field* '}')* '}'

Field           ::= Identifier ':' (StringLiteral | Type) Annotation*
ComputedField   ::= 'computed' Identifier ':' Expression

Type            ::= Identifier ('<' Identifier '>')? '?'?
Annotation      ::= '@' Identifier ('(' Identifier ')')?

ConstraintBlock ::= 'constraint' ':' Expression+

Expression      ::= LogicalOr
LogicalOr       ::= LogicalAnd ('||' LogicalAnd)*
LogicalAnd      ::= Comparison ('&&' Comparison)*
Comparison      ::= Additive (CompOp Additive | 'in' Range)*
Range           ::= ('[' | ']') Additive '..' Additive (']' | '[')
Additive        ::= Multiplicative (('+' | '-') Multiplicative)*
Multiplicative  ::= Unary (('*' | '/') Unary)*
Unary           ::= ('!' | '-') Unary | Primary
Primary         ::= '$' ('.' Identifier)*
                  | '(' Expression ')'
                  | Literal
                  | Identifier ('.' Identifier)*
                  | FunctionCall
FunctionCall    ::= Identifier '(' (Expression (',' Expression)*)? ')'

Literal         ::= IntLiteral | DecimalLiteral | StringLiteral | BoolLiteral
CompOp          ::= '==' | '!=' | '<' | '>' | '<=' | '>='
DottedName      ::= Identifier ('.' Identifier)*
Identifier      ::= [a-zA-Z_][a-zA-Z0-9_]*
```

---

## 21. Codes d'erreur du compilateur

### Erreurs Lexer

| Code | Description | Cause |
|------|-------------|-------|
| BML-L001 | Caractère invalide | Caractère non reconnu (`§`, `€`, etc.) |
| BML-L002 | String non fermée | `"` manquant en fin de chaîne |
| BML-L003 | Commentaire bloc non fermé | `*/` manquant |

### Erreurs Sémantiques

| Code | Description | Cause |
|------|-------------|-------|
| BML-S001 | Référence non résolue | Symbole référencé inexistant ou de mauvais type |
| BML-S002 | Type inconnu | Type non primitif et non déclaré |
| BML-S004 | Cycle de dépendance | Relations `@relation` créant un cycle A → B → A |
| BML-S006 | Relation invalide | Argument de `@relation` différent de `owner`/`ref` |
| BML-S007 | Nom dupliqué / Préfixe d'action invalide | Deux symboles avec le même nom, ou préfixe d'action inconnu |

### Erreurs Tests

| Code | Description | Cause |
|------|-------------|-------|
| BML-T001 | Entity non trouvée | Entity référencée dans `given`/`expect` inexistante |
| BML-T002 | Signal non trouvé | Signal référencé dans le test inexistant |

### Erreurs Permissions

| Code | Description | Cause |
|------|-------------|-------|
| PERM001 | Nom vide | Permission sans nom |
| PERM002 | Entity inexistante | Entity référencée dans la permission non déclarée |
| PERM003 | Accès invalide | Valeur d'accès non reconnue |
| PERM004 | Role manquant (warning) | Permission sans champ `role` |

### Avertissements Gap Detector

| Code | Description | Cause |
|------|-------------|-------|
| BML-G002 | Code mort | Steps après une step terminale (emit/resolve) |
| BML-G003 | Branche conditionnelle vide | `if` avec `then` ET `else` vides |
| BML-G004 | Bool sans défaut dans rule | Champ booléen sans valeur par défaut |
| BML-G005 | Rule vide | Rule sans champs ni conditions |

---

## 22. Artefact compilé

Le compilateur BML produit un `BusinessArtefact` — un objet sérialisable contenant toute la logique métier compilée.

### Structure

```
BusinessArtefact
├── Metadata
│   ├── Version: "1.0"
│   ├── Timestamp: DateTime UTC
│   ├── SourceHash: SHA256 du source BML
│   └── CompilerVersion: version de l'assemblage
├── Entities[]
│   ├── Name, Fields[], Relations[]
├── Signals[]
│   ├── Name, Source, Method, PayloadFields[], Triggers
├── Workflows[]
│   ├── Name, Trigger, LockTarget, Steps[], Compensation[]
├── Rules[]
│   ├── Name, Fields[], Condition, ErrorMessage, HitPolicy
├── Permissions[]
│   ├── Name, Fields[]
├── Migrations[]           (SQL généré)
│   ├── TableName, Sql
├── Routes[]               (HTTP routes)
│   ├── Method, Path, TargetWorkflow
├── Tests[]
│   ├── Name, Given, Signal, Auth, Mock, Expect
├── Knowledge[]
│   ├── Name, KnowledgeType, Fields[]
└── Signature: byte[]?     (signature optionnelle)
```

### Pipeline de compilation

```
Source BML (.bml)
    │
    ├─ 1. Lexer          → Tokens (BmlLexer)
    ├─ 2. Parser          → AST (BmlParser + ExpressionParser)
    ├─ 3. Analyse sémant. → Validation (SemanticAnalyzer, 5 passes)
    │   ├─ Pass 1: Collecte des symboles
    │   ├─ Pass 2: Résolution des références
    │   ├─ Pass 3: Vérification des types
    │   ├─ Pass 4: Détection des cycles
    │   └─ Pass 5: Validation des tests
    ├─ 4. Gap Detector    → Warnings (GapDetectorPass)
    ├─ 5. Permission Anal.→ Validation permissions (PermissionAnalyzerPass)
    ├─ 6. Code Generator  → BusinessArtefact (CodeGeneratorPass)
    ├─ 7. CRUD Generator  → Auto-génération CRUD (CrudGeneratorPass)
    └─ 8. Signer          → Signature optionnelle (SignerPass)
```

---

## 23. GAP ANALYSIS — Ce qui n'est PAS encore implémenté dans BOS

### Légende

| Statut | Signification |
|--------|---------------|
| ✅ | Implémenté et fonctionnel |
| ⚠️ | Partiellement implémenté |
| ❌ | Spécifié dans le langage mais PAS encore implémenté |

---

### 23.1 Système de types

| Feature | Statut | Détail |
|---------|--------|--------|
| Types primitifs (string, int, decimal, bool, uuid, date, datetime, duration, email, url, phone) | ✅ | Reconnus par le lexer et validés par le sémantique |
| Types money, text, float, long, byte | ✅ | Reconnus mais mappés en `TEXT` en SQL (mapping sommaire) |
| **Enums** | ⚠️ | **Le parser les reconnaît dans les fichiers `.bml` MAIS le compilateur ne les traite PAS comme un concept de premier ordre.** Pas de `CompiledEnum` dans le `BusinessArtefact`. Pas de validation que `TaskStatus.Draft` est une valeur valide de l'enum `TaskStatus`. Pas de génération SQL pour les enums. |
| **Types nullable (`?`)** | ⚠️ | **Le parser extrait `TypeNode.IsOptional = true` et le CodeGenerator mappe `IsOptional` dans `CompiledField`. MAIS aucune validation sémantique n'est faite sur les accès à des champs nullable** (pas de warning si `customer.phone.length()` est appelé sur un `phone?`). Pas de `NULL` / `NOT NULL` conditionnel en SQL basé sur `?`. |
| **`map<K,V>`** | ❌ | Le parser reconnaît la syntaxe générique `<T>` avec un seul argument. `map<string, decimal>` avec DEUX arguments génériques n'est pas parsé correctement. |
| **`List<T>` vs `T[]`** | ⚠️ | `List<T>` est parsé via `TypeNode.GenericArg`. La notation `T[]` est mentionnée dans la doc mais **pas parsée par le lexer/parser** (pas de token `[]` en suffixe de type). |
| **Collections `set<T>`** | ❌ | Mentionné dans la doc mais le parser ne gère qu'un seul genericArg et pas de sémantique `set`. |
| **Validation des types génériques imbriqués** | ❌ | Le type à l'intérieur de `List<T>` est validé, mais les niveaux d'imbrication comme `List<List<string>>` ne le sont pas. |

---

### 23.2 Enum

| Feature | Statut | Détail |
|---------|--------|--------|
| Déclaration `enum Nom { Val1 Val2 }` | ✅ | Parsé correctement |
| **Stockage dans le BusinessArtefact** | ❌ | **Pas de `CompiledEnum[]` dans `BusinessArtefact`.** Les enums sont parsés mais perdus à la compilation. |
| **Validation des valeurs d'enum** | ❌ | `task.status == TaskStatus.Draft` — le compilateur ne vérifie PAS que `Draft` est une valeur valide de `TaskStatus`. |
| **Référence Enum dans les types** | ❌ | `status: TaskStatus` — le compilateur ne vérifie PAS que `TaskStatus` est un enum déclaré (traité comme un type inconnu sauf si une entity du même nom existe). |
| **Génération SQL pour enums** | ❌ | Pas de `CREATE TYPE ... AS ENUM` ni de `CHECK` constraint généré. |
| **Enums avec valeurs associées** | ❌ | Pas de support pour `enum Priority { Low = 1, Medium = 2 }` |

---

### 23.3 Value Object

| Feature | Statut | Détail |
|---------|--------|--------|
| Déclaration `value Nom { ... }` | ⚠️ | **Le mot-clé `value` est dans le lexer (`TokenType.Value`) mais PAS dans la liste des BlockKeywords du parser.** Le parser ne parse PAS les blocs `value`. |
| **Contraintes de value object** | ❌ | `constraint:` n'est pas parsé. |
| **Utilisation dans les entities** | ❌ | `total: Money` — Money comme value object n'est pas résolu sémantiquement. |
| **Compilation** | ❌ | Pas de `CompiledValueObject` dans `BusinessArtefact`. |

---

### 23.4 Signal

| Feature | Statut | Détail |
|---------|--------|--------|
| Déclaration et parsing | ✅ | source, method, payload, triggers |
| Génération de routes | ✅ | Pour `source: api` |
| **`permissions:` dans signal** | ❌ | Le champ `permissions` est mentionné dans la doc mais n'est pas extrait spécifiquement par le CodeGenerator (traité comme un champ générique). |
| **`schedule:` pour cron** | ⚠️ | Parsé comme un champ texte, mais **aucune validation du format cron**. |
| **`listen:` pour event** | ⚠️ | Parsé comme un champ texte, mais **pas de validation que l'event référencé existe**. |
| **Validation source/auth cohérence** | ❌ | Pas de vérification que `source: api` a bien `auth: required` et pas `auth: system`. |

---

### 23.5 Workflow

| Feature | Statut | Détail |
|---------|--------|--------|
| Steps: check, action, emit, resolve | ✅ | Parsés et compilés |
| Steps: if/else, parallel, foreach | ✅ | Parsés et compilés avec nesting |
| Steps: wait, call | ✅ | Parsés et compilés |
| trigger, lock, compensation | ✅ | Parsés et compilés |
| **`retry` step** | ⚠️ | Le mot-clé `retry` est dans le lexer mais **le parser ne le gère pas comme un step spécifique** (traité via GenericStepNode). Pas de `RetryStepNode` dans l'AST. |
| **`delay` step** | ⚠️ | Même situation que `retry` — token lexé mais pas de step dédié. |
| **`input:` et `context:` dans workflow** | ⚠️ | Parsés comme des champs génériques mais **pas de validation que les variables déclarées dans `context` correspondent aux `resolve`**. |
| **`where` dans resolve** | ⚠️ | La clause `where` est dans la doc mais **le parser l'aplatit en string** (pas parsée en expression AST). |
| **Conditions de `if` en AST** | ⚠️ | **Les conditions des `if` dans les workflows sont lues comme des strings brutes (`ReadUntilBrace`)**, pas parsées avec l'ExpressionParser. L'ExpressionParser existe mais n'est pas câblé dans le parsing des workflow conditions. |
| **Validation des references dans les steps** | ✅ | check→Rule, action→Action, emit→Event, resolve→Entity, call→Workflow, wait→Signal/Event |

---

### 23.6 Rule

| Feature | Statut | Détail |
|---------|--------|--------|
| Déclaration et parsing | ✅ | condition, error, hit_policy |
| **`result:` et `otherwise:`** | ⚠️ | Parsés comme des champs génériques, mais **pas de sémantique de "rule de calcul"** vs "rule de validation" dans le compilateur. |
| **Parsing des conditions en AST** | ❌ | Les conditions sont stockées comme des **strings brutes**, pas comme des expressions parsées. L'ExpressionParser n'est pas utilisé pour les rules. |
| **Évaluation runtime des rules** | ❌ | Les rules sont compilées mais pas encore évaluables par le runtime. |

---

### 23.7 Action

| Feature | Statut | Détail |
|---------|--------|--------|
| Déclaration et parsing | ✅ | driver, entity, params |
| Validation des préfixes built-in | ✅ | database, http, email, queue, log, event |
| **Actions avec paramètres `(item: OrderItem)`** | ❌ | La syntaxe est dans la doc mais **le parser ne gère pas les paramètres entre parenthèses dans la déclaration d'action**. |
| **Drivers custom** | ❌ | Le registre d'actions custom n'est pas implémenté. |
| **Drivers file.* et mcp.call** | ⚠️ | Les préfixes `file` et `mcp` ne sont **pas dans la liste des préfixes built-in validés** par le sémantique (seulement : database, http, email, queue, log, event). |

---

### 23.8 Knowledge

| Feature | Statut | Détail |
|---------|--------|--------|
| Déclaration et parsing | ✅ | Parsé correctement |
| Compilation | ✅ | `CompiledKnowledge` avec `KnowledgeType` |
| **Sous-types (domain, decision, context, antipattern)** | ⚠️ | Le type est extrait du champ `type` mais **le parser ne reconnaît pas la syntaxe `knowledge domain NomK` avec deux identifiants après `knowledge`**. Seul `knowledge NomK { type: "domain" }` fonctionne via les champs. |
| **Champs structurés (related, tags, prevents, etc.)** | ⚠️ | Parsés comme des champs texte génériques, pas de validation sémantique. |

---

### 23.9 Permission et Rôles

| Feature | Statut | Détail |
|---------|--------|--------|
| Permission déclaration et parsing | ✅ | Parsé et compilé |
| Validation (PERM001-PERM004) | ✅ | Entity existe, accès valide, role présent |
| **`role` comme bloc de premier ordre** | ❌ | **Le mot-clé `role` n'est PAS dans le lexer**. Les rôles ne sont pas parsés. La doc montre `role admin { inherits: manager }` mais ce n'est pas implémenté. |
| **`inherits:` (héritage de rôles)** | ❌ | Pas de mécanisme d'héritage de rôles. |
| **`constraint:` dans permission** | ❌ | Les contraintes d'accès (`order.customer_id == signal.auth.user_id`) sont parsées comme des champs texte, pas comme des expressions évaluables. |
| **Permissions sur signaux** | ❌ | Le bloc `signals:` dans une permission n'est pas traité spécifiquement. |
| **Lien signal ↔ permission** | ❌ | Le champ `permissions:` dans un signal n'est pas lié aux déclarations de permission. |

---

### 23.10 Test

| Feature | Statut | Détail |
|---------|--------|--------|
| given, signal, auth, mock, expect | ✅ | Parsés et compilés |
| Validation entity/signal references | ✅ | BML-T001, BML-T002 |
| **`check:` dans test** | ❌ | La doc montre `check: CreditLimitOk` dans un test de rule, mais **le parser ne reconnaît pas `check` comme section de test** (seulement given/signal/auth/mock/expect). |
| **`expect: pass / fail`** | ❌ | La doc montre `expect: pass` comme résultat simple mais le parser attend un bloc `expect { ... }` avec des assertions structurées. |
| **Exécution des tests** | ❌ | Les tests sont compilés mais **pas encore exécutables par le runtime**. |

---

### 23.11 Alert

| Feature | Statut | Détail |
|---------|--------|--------|
| **Déclaration `alert`** | ❌ | **Le mot-clé `alert` est dans le lexer (`TokenType.Alert`) mais n'est PAS dans les BlockKeywords du parser.** Les blocs `alert { }` ne sont pas parsés. |
| **Compilation** | ❌ | Pas de `CompiledAlert` dans `BusinessArtefact`. |
| **Métriques runtime** | ❌ | Le système d'observabilité n'évalue pas les alertes. |

---

### 23.12 Modularité

| Feature | Statut | Détail |
|---------|--------|--------|
| **`namespace`** | ❌ | **Pas de token `namespace` dans le lexer**. Non parsé. |
| **`import`** | ❌ | **Pas de token `import` dans le lexer**. Non parsé. |
| **Compilation multi-fichiers** | ⚠️ | Le CLI lit tous les `.bml` d'un dossier et les concatène, mais **il n'y a pas de résolution de namespace ni de gestion des imports**. |

---

### 23.13 Expressions

| Feature | Statut | Détail |
|---------|--------|--------|
| Opérateurs arithmétiques (+, -, *, /) | ✅ | ExpressionParser |
| Opérateurs de comparaison (==, !=, <, >, <=, >=) | ✅ | ExpressionParser |
| Opérateurs logiques (&&, \|\|, !) | ✅ | ExpressionParser |
| Accès membre (a.b.c) | ✅ | MemberAccessExpr |
| Ranges (`x in [1..10]`) | ✅ | InRangeExpr |
| Contexte `$` | ✅ | ContextReferenceExpr |
| Littéraux (int, decimal, string, bool) | ✅ | LiteralExpr |
| **Appels de fonction (`sum()`, `count()`, etc.)** | ❌ | **L'ExpressionParser ne parse PAS les appels de fonction.** `sum(orders.total)` n'est pas reconnu — le parser ne gère pas `Identifier(args)`. |
| **Opérateur modulo `%`** | ❌ | Mentionné dans la doc mais **pas dans le lexer** (pas de token `Percent`). |
| **Mots-clés `and` / `or` / `not`** | ❌ | La doc les mentionne mais **seuls `&&`, `\|\|`, `!` sont dans le lexer**. Pas d'alias textuels. |
| **Accès par index `items[0]`** | ❌ | Mentionné dans la doc mais **pas parsé** (pas de gestion des crochets dans les expressions). |
| **Câblage dans les workflows/rules** | ❌ | L'ExpressionParser existe mais **n'est utilisé nulle part dans le pipeline principal**. Les conditions de workflow et de rules sont des strings brutes. |

---

### 23.14 Divers

| Feature | Statut | Détail |
|---------|--------|--------|
| **`computed` fields** | ⚠️ | Le mot-clé `computed` est dans le lexer. Le parser le reconnaît **mais ne parse pas l'expression après les `:`**. L'expression est stockée comme un nom de champ, pas comme un AST d'expression. |
| **CRUD auto-généré** | ✅ | CrudGeneratorPass fonctionnel |
| **Signing des artefacts** | ✅ | SignerPass avec clés RSA |
| **Suggestions de typos (Levenshtein)** | ✅ | Dans toutes les erreurs sémantiques |
| **Migration SQL** | ✅ | PostgreSQL, CREATE TABLE |
| **Migration SQL pour relations** | ❌ | Pas de `FOREIGN KEY` générées, pas de tables de jointure pour les relations `owner`. |
| **Migration SQL incrémentale** | ❌ | Seulement `CREATE TABLE IF NOT EXISTS`, pas de `ALTER TABLE`. |

---

### 23.15 Résumé des gaps critiques

Les gaps les plus importants, classés par impact :

#### Priorité 1 — Fondamentaux du langage

1. **Enums non compilés** — Les enums sont parsés puis perdus. Pas de validation des valeurs, pas de SQL généré.
2. **ExpressionParser non câblé** — L'ExpressionParser existe mais les conditions de rules et workflows restent des strings brutes.
3. **Value objects non parsés** — Le bloc `value { }` n'est pas reconnu par le parser.
4. **Roles non parsés** — Le bloc `role { }` n'a pas de token dans le lexer.

#### Priorité 2 — Complétude de la spec

5. **Alertes non parsées** — Le token existe mais le parser ne crée pas de bloc.
6. **Namespace/Import non implémentés** — Pas de tokens dans le lexer.
7. **Appels de fonction dans les expressions** — `sum()`, `count()`, `contains()` non parsés.
8. **Types nullable sans validation** — `?` est reconnu mais aucune vérification d'accès null-safe.

#### Priorité 3 — Qualité et robustesse

9. **`retry`/`delay` comme steps dédiés** — Traités en generic, pas de sémantique.
10. **Actions avec paramètres** — `action Foo(item: T)` non parsé.
11. **`map<K,V>` multi-générique** — Un seul argument générique supporté.
12. **Migrations SQL incomplètes** — Pas de FK, pas d'ALTER TABLE, pas d'enum SQL.
13. **Drivers `file.*` et `mcp.call`** — Pas dans les préfixes validés.
14. **`check:` et `expect: pass` dans les tests** — Syntaxe doc non reconnue par le parser.
