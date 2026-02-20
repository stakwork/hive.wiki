# iOS Features & Planning API Reference

API endpoints for managing features, phases, user stories, deep research, and AI generation on the plan page.

---

## Authentication

Same as [ios-tasks-api.md](./ios-tasks-api.md#authentication) — use `Authorization: Bearer <token>` from the Sphinx token exchange.

---

## Features

### List Features

```
GET /api/features?workspaceId={workspaceId}
```

**Query Parameters:**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `workspaceId` | string | yes | - | Workspace UUID |
| `page` | int | no | `1` | Page number |
| `limit` | int | no | `10` | Items per page (1-100) |
| `status` | string | no | - | Comma-separated: `BACKLOG`, `PLANNED`, `IN_PROGRESS`, `COMPLETED`, `CANCELLED`, `ERROR`, `BLOCKED` |
| `priority` | string | no | - | Comma-separated: `LOW`, `MEDIUM`, `HIGH`, `CRITICAL` |
| `assigneeId` | string | no | - | User ID, or `"UNASSIGNED"` for unassigned |
| `search` | string | no | - | Free text search |
| `sortBy` | string | no | - | `title`, `createdAt`, `updatedAt` |
| `sortOrder` | string | no | - | `asc` or `desc` |
| `needsAttention` | string | no | - | `"true"` to filter features needing attention |

**Response (200):**

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "title": "string",
      "status": "BACKLOG | PLANNED | IN_PROGRESS | COMPLETED | CANCELLED | ERROR | BLOCKED",
      "priority": "LOW | MEDIUM | HIGH | CRITICAL",
      "createdAt": "datetime",
      "updatedAt": "datetime",
      "assignee": { "id": "string", "name": "string", "email": "string", "image": "string" },
      "createdBy": { "id": "string", "name": "string", "email": "string", "image": "string" },
      "_count": { "userStories": 5, "stakworkRuns": 2 }
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 10,
    "totalCount": 42,
    "totalPages": 5,
    "hasMore": true,
    "totalCountWithoutFilters": 50
  }
}
```

---

### Get Feature Detail

```
GET /api/features/{featureId}
```

Returns the full feature with brief, requirements, architecture, user stories, phases, and tasks.

**Query Parameters:**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `sortBy` | string | no | `updatedAt` | Sort nested tasks by: `createdAt`, `updatedAt`, `order` |

**Response (200):**

```json
{
  "success": true,
  "data": {
    "id": "string",
    "title": "string",
    "brief": "string | null",
    "requirements": "string | null",
    "architecture": "string | null",
    "personas": ["string"],
    "diagramUrl": "string | null",
    "diagramS3Key": "string | null",
    "status": "FeatureStatus",
    "priority": "FeaturePriority",
    "createdAt": "datetime",
    "updatedAt": "datetime",
    "workspace": { "id": "string", "name": "string", "slug": "string" },
    "assignee": { "id": "string", "name": "string", "email": "string", "image": "string" },
    "createdBy": { "id": "string", "name": "string", "email": "string", "image": "string" },
    "updatedBy": { "id": "string", "name": "string", "email": "string", "image": "string" },
    "userStories": [
      {
        "id": "string",
        "title": "string",
        "order": 0,
        "completed": false,
        "createdAt": "datetime",
        "updatedAt": "datetime"
      }
    ],
    "phases": [
      {
        "id": "string",
        "name": "string",
        "description": "string | null",
        "status": "NOT_STARTED | IN_PROGRESS | DONE | BLOCKED",
        "order": 0,
        "tasks": [
          {
            "id": "string",
            "title": "string",
            "description": "string | null",
            "status": "TODO | IN_PROGRESS | DONE | CANCELLED | BLOCKED",
            "priority": "LOW | MEDIUM | HIGH | CRITICAL",
            "order": 0,
            "phaseId": "string",
            "dependsOnTaskIds": ["string"],
            "assignee": { "id": "string", "name": "string", "image": "string" },
            "repository": { "id": "string", "name": "string", "repositoryUrl": "string" }
          }
        ]
      }
    ],
    "tasks": []
  }
}
```

The top-level `tasks` array contains tasks with no phase assignment. Phase-assigned tasks are nested under their phase.

---

### Create Feature

```
POST /api/features
```

**Request Body:**

```json
{
  "title": "string (required)",
  "workspaceId": "string (required)",
  "brief": "string (optional)",
  "requirements": "string (optional)",
  "architecture": "string (optional)",
  "personas": ["string"],
  "status": "FeatureStatus (optional)",
  "priority": "FeaturePriority (optional)",
  "assigneeId": "string (optional)"
}
```

**Response (201):**

```json
{
  "success": true,
  "data": {
    "id": "string",
    "title": "string",
    "status": "BACKLOG",
    "priority": "LOW",
    "workspace": { "id": "string", "name": "string", "slug": "string" },
    "assignee": null,
    "createdBy": { "id": "string", "name": "string" },
    "_count": { "userStories": 0 }
  }
}
```

---

### Update Feature

```
PATCH /api/features/{featureId}
```

**Request Body (all optional):**

```json
{
  "title": "string",
  "brief": "string | null",
  "requirements": "string | null",
  "architecture": "string | null",
  "personas": ["string"],
  "status": "FeatureStatus",
  "priority": "FeaturePriority",
  "assigneeId": "string | null"
}
```

**Response (200):** `{ "success": true, "data": { ...updatedFeature } }`

---

### Delete Feature

Soft delete — sets `deleted: true`.

```
DELETE /api/features/{featureId}
```

**Response (200):** `{ "success": true, "message": "Feature deleted successfully" }`

---

### Create Feature from Transcript

Creates a feature from a voice transcript or conversation, optionally kicking off deep research.

```
POST /api/features/create-feature
```

**Request Body:**

```json
{
  "workspaceSlug": "string (required)",
  "transcript": "string or [{ role: 'user' | 'assistant', content: 'string' }]",
  "deepResearch": false,
  "autoAccept": false
}
```

**Response (201):**

```json
{
  "success": true,
  "featureId": "string",
  "workspaceId": "string",
  "title": "string",
  "run": {
    "id": "string",
    "type": "ARCHITECTURE",
    "status": "PENDING",
    "projectId": null
  }
}
```

The `run` field is only present when `deepResearch: true`. The run result arrives asynchronously via Stakwork webhook. Poll `GET /api/stakwork/runs` or subscribe to Pusher for updates.

---

## Deep Research & AI Generation

### Kick Off a Stakwork Run (Deep Research, Task Generation, etc.)

```
POST /api/stakwork/ai/generate
```

**Request Body:**

```json
{
  "type": "ARCHITECTURE | TASK_GENERATION | USER_STORIES | REQUIREMENTS",
  "workspaceId": "string (required)",
  "featureId": "string (optional)",
  "params": {},
  "history": [{ "role": "user | assistant", "content": "string" }],
  "includeHistory": false,
  "autoAccept": false
}
```

| Type | Description |
|---|---|
| `ARCHITECTURE` | Deep research — generates architecture document for a feature |
| `TASK_GENERATION` | Generates implementation tasks/tickets from the feature |
| `USER_STORIES` | Generates user stories from the feature brief |
| `REQUIREMENTS` | Generates detailed requirements |

**Response (201):**

```json
{
  "success": true,
  "run": {
    "id": "string",
    "type": "ARCHITECTURE",
    "status": "PENDING",
    "workspaceId": "string",
    "featureId": "string | null",
    "projectId": null,
    "createdAt": "datetime"
  }
}
```

Results arrive asynchronously. Monitor via Pusher or polling.

---

### List Stakwork Runs

```
GET /api/stakwork/runs?workspaceId={workspaceId}
```

**Query Parameters:**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `workspaceId` | string | yes | - | Workspace UUID |
| `type` | string | no | - | Filter by `StakworkRunType` |
| `featureId` | string | no | - | Filter by feature |
| `status` | string | no | - | Filter by `WorkflowStatus` |
| `limit` | int | no | `20` | Items per page (1-100) |
| `offset` | int | no | `0` | Offset for pagination |

**Response (200):**

```json
{
  "success": true,
  "runs": [
    {
      "id": "string",
      "type": "ARCHITECTURE | TASK_GENERATION | USER_STORIES | REQUIREMENTS",
      "status": "PENDING | IN_PROGRESS | COMPLETED | ERROR | HALTED | FAILED",
      "result": "string | null (the generated content)",
      "dataType": "string",
      "decision": "ACCEPTED | REJECTED | FEEDBACK | null",
      "feedback": "string | null",
      "featureId": "string | null",
      "projectId": null,
      "autoAccept": false,
      "createdAt": "datetime",
      "updatedAt": "datetime"
    }
  ],
  "total": 5,
  "limit": 20,
  "offset": 0
}
```

---

### Accept / Reject a Plan

This is how you accept or reject the result of a deep research or generation run.

```
PATCH /api/stakwork/runs/{runId}/decision
```

**Request Body:**

```json
{
  "decision": "ACCEPTED | REJECTED | FEEDBACK",
  "feedback": "string (required when decision is FEEDBACK)",
  "featureId": "string (required when decision is ACCEPTED)"
}
```

**Response (200):**

```json
{
  "success": true,
  "run": {
    "id": "string",
    "type": "ARCHITECTURE",
    "status": "COMPLETED",
    "decision": "ACCEPTED",
    "feedback": null,
    "featureId": "string",
    "updatedAt": "datetime"
  }
}
```

When accepting an `ARCHITECTURE` run, the result is written to `feature.architecture`. Broadcasts `stakwork-run-decision` on Pusher channel `workspace-{slug}`.

---

### Stop a Run

```
POST /api/stakwork/runs/{runId}/stop
```

**Response (200):**

```json
{
  "success": true,
  "run": {
    "id": "string",
    "status": "HALTED",
    "updatedAt": "datetime"
  }
}
```

---

### Generate AI Content (Streaming)

Generates content inline via streaming (not async Stakwork). Returns an SSE stream.

```
POST /api/features/{featureId}/generate
```

**Request Body:**

```json
{
  "type": "userStories | requirements | architecture | phasesTickets | tickets",
  "existingStories": ["string"] 
}
```

`existingStories` is only used when `type` is `userStories` (to avoid duplicates).

**Response:** SSE stream (Vercel AI SDK format). Shape depends on `type`:

| Type | Streamed Shape |
|---|---|
| `userStories` | Array of story title strings |
| `requirements` | Text content |
| `architecture` | Text content |
| `phasesTickets` | Phases with nested tasks (title, description, priority, dependencies) |
| `tickets` | Same as phasesTickets |

---

## Phases

### Create Phase

```
POST /api/features/{featureId}/phases
```

**Request Body:**

```json
{
  "name": "string (required)",
  "description": "string (optional)"
}
```

**Response (201):**

```json
{
  "success": true,
  "data": {
    "id": "string",
    "name": "string",
    "description": "string | null",
    "status": "NOT_STARTED",
    "order": 0,
    "featureId": "string",
    "_count": { "tasks": 0 }
  }
}
```

---

### Get Phase Detail

```
GET /api/phases/{phaseId}
```

**Response (200):**

```json
{
  "success": true,
  "data": {
    "id": "string",
    "name": "string",
    "description": "string | null",
    "status": "NOT_STARTED | IN_PROGRESS | DONE | BLOCKED",
    "order": 0,
    "feature": { "id": "string", "title": "string", "workspaceId": "string" },
    "tasks": [{ "...task fields" }]
  }
}
```

---

### Update Phase

```
PATCH /api/phases/{phaseId}
```

**Request Body (all optional):**

```json
{
  "name": "string",
  "description": "string",
  "status": "NOT_STARTED | IN_PROGRESS | DONE | BLOCKED",
  "order": 0
}
```

**Response (200):** `{ "success": true, "data": { ...phase } }`

---

### Delete Phase

```
DELETE /api/phases/{phaseId}
```

**Response (200):** `{ "success": true, "message": "Phase deleted successfully" }`

---

## User Stories

### List User Stories

```
GET /api/features/{featureId}/user-stories
```

**Response (200):**

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "title": "string",
      "order": 0,
      "completed": false,
      "createdAt": "datetime",
      "updatedAt": "datetime",
      "createdBy": { "id": "string", "name": "string" },
      "updatedBy": { "id": "string", "name": "string" }
    }
  ]
}
```

---

### Create User Story

```
POST /api/features/{featureId}/user-stories
```

**Request Body:**

```json
{
  "title": "string (required)"
}
```

**Response (201):** `{ "success": true, "data": { ...story } }`

---

### Update User Story

```
PATCH /api/user-stories/{storyId}
```

**Request Body (all optional):**

```json
{
  "title": "string",
  "order": 0,
  "completed": true
}
```

**Response (200):** `{ "success": true, "data": { ...story } }`

---

### Delete User Story

Hard delete.

```
DELETE /api/user-stories/{storyId}
```

**Response (200):** `{ "success": true, "message": "User story deleted successfully" }`

---

### Reorder User Stories

```
POST /api/features/{featureId}/user-stories/reorder
```

**Request Body:**

```json
{
  "stories": [
    { "id": "string", "order": 0 },
    { "id": "string", "order": 1 }
  ]
}
```

**Response (200):** `{ "success": true, "data": [{ ...reorderedStories }] }`

---

## Tickets (Tasks within Features)

### Create Ticket

```
POST /api/features/{featureId}/tickets
```

**Request Body:**

```json
{
  "title": "string (required)",
  "description": "string (optional)",
  "phaseId": "string | null (optional)",
  "assigneeId": "string | null (optional)",
  "repositoryId": "string | null (optional)",
  "status": "TODO | IN_PROGRESS | DONE | CANCELLED | BLOCKED",
  "priority": "LOW | MEDIUM | HIGH | CRITICAL",
  "dependsOnTaskIds": ["string"],
  "runBuild": true,
  "runTestSuite": true,
  "autoMerge": false
}
```

**Response (201):** `{ "success": true, "data": { ...ticket } }`

---

### Get Ticket Detail

```
GET /api/tickets/{ticketId}
```

**Response (200):**

```json
{
  "success": true,
  "data": {
    "id": "string",
    "title": "string",
    "description": "string | null",
    "status": "TaskStatus",
    "priority": "Priority",
    "order": 0,
    "featureId": "string",
    "phaseId": "string | null",
    "dependsOnTaskIds": ["string"],
    "assignee": { "id": "string", "name": "string", "image": "string" },
    "phase": { "id": "string", "name": "string", "status": "PhaseStatus" },
    "feature": { "id": "string", "title": "string", "workspaceId": "string" },
    "createdBy": { "id": "string", "name": "string" },
    "updatedBy": { "id": "string", "name": "string" }
  }
}
```

---

### Update Ticket

```
PATCH /api/tickets/{ticketId}
```

**Request Body (all optional):**

```json
{
  "title": "string",
  "description": "string",
  "status": "TaskStatus",
  "workflowStatus": "WorkflowStatus",
  "priority": "Priority",
  "order": 0,
  "phaseId": "string | null",
  "assigneeId": "string | null",
  "repositoryId": "string | null",
  "dependsOnTaskIds": ["string"],
  "runBuild": true,
  "runTestSuite": true,
  "autoMerge": false
}
```

**Response (200):** `{ "success": true, "data": { ...ticket } }`

Validates against circular and self-dependencies.

---

### Delete Ticket

```
DELETE /api/tickets/{ticketId}
```

**Response (200):** `{ "success": true, "message": "Ticket deleted successfully" }`

---

### Reorder Tickets

Can also move tickets between phases.

```
POST /api/tickets/reorder
```

**Request Body:**

```json
{
  "tasks": [
    { "id": "string", "order": 0, "phaseId": "string | null" },
    { "id": "string", "order": 1, "phaseId": "string | null" }
  ]
}
```

**Response (200):** `{ "success": true, "data": [{ ...reorderedTickets }] }`

---

### Bulk Assign All Tasks

Assigns all unassigned TODO tasks in the first phase to the system task coordinator.

```
POST /api/features/{featureId}/tasks/assign-all
```

**Request Body:** None.

**Response (200):**

```json
{
  "success": true,
  "count": 5
}
```

---

## Real-Time Updates (Pusher)

| Channel | Event | Payload | Description |
|---|---|---|---|
| `workspace-{slug}` | `stakwork-run-update` | `{ runId, status, type, featureId }` | Stakwork run status changed |
| `workspace-{slug}` | `stakwork-run-decision` | `{ runId, decision, featureId }` | Plan accepted/rejected |

---

## Enums

| Enum | Values |
|---|---|
| **FeatureStatus** | `BACKLOG`, `PLANNED`, `IN_PROGRESS`, `COMPLETED`, `CANCELLED`, `ERROR`, `BLOCKED` |
| **FeaturePriority** | `LOW`, `MEDIUM`, `HIGH`, `CRITICAL` |
| **PhaseStatus** | `NOT_STARTED`, `IN_PROGRESS`, `DONE`, `BLOCKED` |
| **StakworkRunType** | `ARCHITECTURE`, `TASK_GENERATION`, `USER_STORIES`, `REQUIREMENTS` |
| **StakworkRunDecision** | `ACCEPTED`, `REJECTED`, `FEEDBACK` |
| **WorkflowStatus** | `PENDING`, `IN_PROGRESS`, `COMPLETED`, `ERROR`, `HALTED`, `FAILED` |
| **TaskStatus** | `TODO`, `IN_PROGRESS`, `DONE`, `CANCELLED`, `BLOCKED` |
| **Priority** | `LOW`, `MEDIUM`, `HIGH`, `CRITICAL` |

---

## Typical Flows

### Create a feature and run deep research

1. `POST /api/features/create-feature` with `deepResearch: true`
2. Receive `featureId` and `run.id` in response
3. Poll `GET /api/stakwork/runs?featureId={featureId}&type=ARCHITECTURE` or listen on Pusher `workspace-{slug}` for `stakwork-run-update`
4. When run status is `COMPLETED`, the `result` field contains the generated architecture
5. `PATCH /api/stakwork/runs/{runId}/decision` with `decision: "ACCEPTED"` to write architecture to the feature

### Generate tasks from a feature

1. `POST /api/stakwork/ai/generate` with `type: "TASK_GENERATION"` and `featureId`
2. Wait for run to complete (Pusher or polling)
3. Accept with `PATCH /api/stakwork/runs/{runId}/decision` → `decision: "ACCEPTED"`
4. Tasks are created under the feature's phases

### Inline AI generation (streaming)

1. `POST /api/features/{featureId}/generate` with `type: "phasesTickets"`
2. Consume SSE stream for real-time results
3. Save results client-side by creating tickets via `POST /api/features/{featureId}/tickets`
