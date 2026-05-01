---
name: api-spec-designer
description: Designs REST API endpoints for web applications — covering routes, request/response shapes, authentication rules, error codes, and validation. Use this skill whenever the user is adding a new feature that needs an API endpoint, integrating with an external service, or asking how the frontend and backend should communicate. Trigger for phrases like "I need an endpoint for", "how should the API work", "what routes do I need", "design the API for", "what should the request look like", "how do I connect frontend to backend", or when a new feature is being designed that clearly involves data exchange. Don't wait to be asked explicitly — if a feature involves a client making requests to a server, this skill applies. Calls brand-context-loader first to pick up framework, auth, and conventions from brand.md.
---

# API Spec Designer

Designs clean, consistent REST APIs. Enforces standard patterns; flags deviations.

---

## Step 0: Load brand context

Call `brand-context-loader` first. From `brand.md → Tech Stack`, extract:
- **Framework** — Express, Flask, Django, FastAPI, NestJS, Rails. Drives the starter code skeleton (Step 6)
- **Auth pattern** — Bearer token / session / API key. Drives the auth matrix
- **Existing naming conventions** — check `brand.md → Tech Stack` or sample an existing route file

---

## Step 1: Intake

Accept in any form:
- **Feature description** → derive the endpoints needed
- **Existing route file** → audit and extend
- **User story** (e.g. "user scans a QR code, sees details, can report an issue") → map to endpoints

If unclear, ask ONE question:
> "Who is calling this endpoint — the web app, a mobile client, an external system, or an unauthenticated public request?"

Then proceed.

---

## Step 2: Endpoint Map

Before writing specs, list all endpoints needed:

```
ENDPOINT MAP
────────────────────────────────────────
GET    /assets              → List all assets (with filters)
GET    /assets/:id          → Get single asset
POST   /assets              → Create asset
PATCH  /assets/:id          → Update asset fields
DELETE /assets/:id          → Soft delete asset
POST   /assets/:id/scan     → Log a scan event
```

Group by resource. Use standard REST verbs. Flag any endpoints that deviate from REST conventions and explain why.

---

## Step 3: Full Endpoint Spec

For each endpoint, output a complete spec block:

```
────────────────────────────────────────
POST /assets
────────────────────────────────────────
Description: Create a new asset record

Auth: Required — Bearer token (admin or manager role)

Request Body (application/json):
{
  "name": "string, required",
  "serial_number": "string, optional",
  "category_id": "uuid, required",
  "location_id": "uuid, required",
  "client_id": "uuid, required",
  "custom_fields": "object, optional"
}

Success Response — 201 Created:
{
  "id": "uuid",
  "name": "string",
  "created_at": "ISO 8601 timestamp"
}

Error Responses:
  400 Bad Request     → Missing required fields or invalid types
  401 Unauthorized    → No token or expired token
  403 Forbidden       → User lacks permission for this client_id
  409 Conflict        → serial_number already exists
  500 Internal Error  → Unexpected server error

Validation Rules:
  - name: max 255 chars, no leading/trailing whitespace
  - serial_number: unique per client if provided
  - category_id and location_id must exist in DB before insert

Side Effects:
  - Logs creation event to asset_history table
────────────────────────────────────────
```

Always include: description, auth requirements, request shape, success response, all error cases, validation rules, side effects.

---

## Step 4: Auth & Permission Matrix

After the endpoint map, always output an auth matrix:

```
PERMISSION MATRIX
─────────────────────────────────────────────────
Endpoint                  | Public | User | Admin
─────────────────────────────────────────────────
GET  /assets/:id/scan     |  ✅    |  ✅  |  ✅
GET  /assets              |  ❌    |  ✅  |  ✅
POST /assets              |  ❌    |  ❌  |  ✅
DELETE /assets/:id        |  ❌    |  ❌  |  ✅
─────────────────────────────────────────────────
```

Flag any endpoint that is public-facing — these need extra scrutiny on input validation.

---

## Step 5: Error Response Standard

Define a consistent error envelope for the entire API:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "serial_number is required",
    "field": "serial_number"
  }
}
```

Standard error codes to use:
| Code | HTTP Status | When |
|---|---|---|
| `VALIDATION_ERROR` | 400 | Missing or invalid input |
| `UNAUTHORIZED` | 401 | No token / expired |
| `FORBIDDEN` | 403 | Valid token, wrong permissions |
| `NOT_FOUND` | 404 | Resource doesn't exist |
| `CONFLICT` | 409 | Duplicate unique field |
| `INTERNAL_ERROR` | 500 | Unexpected failure |

---

## Step 6: Starter Route Skeleton

Generate a starter file matching the brand's framework from `brand.md → Tech Stack → Framework`.

**Express (Node.js):**
```javascript
const express = require('express');
const router = express.Router();
const { authenticate, authorize } = require('../middleware/auth');
const { validateBody } = require('../middleware/validate');
const { createAssetSchema } = require('../validators/assets');

router.post(
  '/',
  authenticate,
  authorize(['admin', 'manager']),
  validateBody(createAssetSchema),
  async (req, res) => {
    try {
      // TODO: implement
      res.status(201).json({});
    } catch (err) {
      res.status(500).json({ error: { code: 'INTERNAL_ERROR', message: err.message } });
    }
  }
);

module.exports = router;
```

**Flask (Python):**
```python
from flask import Blueprint, request, jsonify
from .auth import require_auth, require_role
from .validators import validate_create_asset

bp = Blueprint('assets', __name__)

@bp.post('/assets')
@require_auth
@require_role(['admin', 'manager'])
@validate_create_asset
def create_asset():
    try:
        # TODO: implement
        return jsonify({}), 201
    except Exception as e:
        return jsonify({'error': {'code': 'INTERNAL_ERROR', 'message': str(e)}}), 500
```

**FastAPI (Python):**
```python
from fastapi import APIRouter, Depends, HTTPException
from .auth import get_current_user, require_role
from .schemas import CreateAssetRequest, AssetResponse

router = APIRouter()

@router.post('/assets', response_model=AssetResponse, status_code=201)
async def create_asset(
    payload: CreateAssetRequest,
    user = Depends(require_role(['admin', 'manager']))
):
    # TODO: implement
    return {}
```

Adapt to the brand's framework. Skip the skeleton if the brand already has an established pattern visible in the codebase.

---

## Step 7: External Integration Notes

For endpoints that receive webhooks from external systems (ERPs, payment processors, automation platforms, CRM webhooks):
- **Signature verification** — verify HMAC or equivalent before processing
- **Idempotency keys** — store and reject duplicate deliveries
- **Async processing** — queue the payload, don't process inline; return 200 immediately so the sender doesn't retry unnecessarily
- **Document the incoming payload shape fully** — external systems can't be debugged easily once they're live
- **Rate limiting** — prevent accidental flood if the external system misbehaves

---

## Behavior Rules

- **Design first, code second.** The spec is the contract. Don't skip to implementation.
- **Every error case documented.** If it can fail, it must be in the spec.
- **Consistent naming always.** camelCase in JSON, snake_case in DB, kebab-case in URLs — unless the brand declares a different convention.
- **No undocumented side effects.** If an endpoint touches more than one table or triggers an external event, say so.
- **Auth matrix always included.** Never leave auth assumptions implicit.
