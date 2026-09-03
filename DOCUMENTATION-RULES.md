# Documentation Maintenance Rules

> This document defines standards for maintaining UNILINK-DOCS. Follow these rules to keep documentation accurate, usable, and trustworthy.

---

## Core Principle

**Code is the source of truth. Documentation must match code.**

If documentation contradicts code, the documentation is wrong. Fix it immediately.

---

## Rule 1: Status Labels

### Every major document must have a status header

```markdown
> Status: IMPLEMENTED
> Last verified: YYYY-MM-DD
> Source: Repository/Component
```

### Valid statuses:

| Status | Meaning | Example |
|---|---|---|
| `IMPLEMENTED` | Feature/API/entity exists and is working in production | User authentication |
| `PARTIALLY IMPLEMENTED` | Feature exists but has limitations or is incomplete | Mobile app (web exists, native planned) |
| `PLANNED` | Feature is scheduled but does NOT exist yet | AI premium tier |
| `DEPRECATED` | Feature has been removed or is no longer supported | Old auth method |
| `UNKNOWN` | Information is not available or needs verification | Some admin analytics |

### Update on every change

When code is updated:
1. Change status if needed
2. Update "Last verified" date
3. Update source references
4. Never mark PLANNED as IMPLEMENTED without code

---

## Rule 2: Source Traceability

### Every substantial claim must be traceable

**Good:**
```markdown
Source:
- https://github.com/Bryanna-21/UNILINK-BACKEND/blob/main/src/models/User.js#L1-L50
- https://github.com/Bryanna-21/UNILINK-FRONTEND/blob/main/src/services/api.js#L40-L60
```

**Bad:**
```markdown
The API requires authentication.
```

**Good:**
```markdown
The API requires JWT authentication.

Source:
- UNILINK-BACKEND: src/middleware/auth.middleware.js#L1-L25
- UNILINK-FRONTEND: src/services/api.js#L50-L60 (token attachment)
```

### Include line numbers when possible

Point to specific lines so readers can verify:
- Wrong: `See UNILINK-BACKEND/src/models/User.js`
- Right: `See UNILINK-BACKEND/src/models/User.js#L1-L50`

---

## Rule 3: No Secrets

### NEVER commit:

❌ API keys
❌ Database passwords
❌ JWT secrets
❌ Authentication tokens
❌ Private credentials
❌ Real user data
❌ Real API keys from services (Cloudinary, email providers, etc.)

### Use placeholders:

```bash
# Good
DATABASE_URL=<secret>
JWT_SECRET=<secret>
CLOUDINARY_API_KEY=<secret>
SIB_API_KEY=<secret>

# Bad
DATABASE_URL=mongodb://user:password@host:27017/db
JWT_SECRET=my-super-secret-key-12345
CLOUDINARY_API_KEY=akj234kljl_my_actual_key
```

---

## Rule 4: No Fictional Features

### NEVER document features that don't exist

**Wrong:**
```markdown
UniLink offers premium subscriptions with exclusive features.
```
→ Premium subscriptions are PLANNED, not IMPLEMENTED.

**Right:**
```markdown
> Status: PLANNED

UniLink will offer premium subscriptions in the future with exclusive features.
```

### If it's planned, mark it PLANNED

```markdown
## Premium Features

> Status: PLANNED
> Estimated launch: Q4 2026

The following features are in development:
- Premium member badge
- Advanced analytics
- Priority support
```

### Never claim partial features as complete

**Wrong:**
```markdown
UniLink has a native mobile app.
```
→ The web app exists, but native app is planned.

**Right:**
```markdown
## Mobile Access

> Status: PARTIALLY IMPLEMENTED

UniLink is currently accessible via:
- **Web app** (IMPLEMENTED): Fully responsive React application
- **Native mobile app** (PLANNED): iOS and Android apps in development
```

---

## Rule 5: Accuracy Audit Checklist

Before committing documentation changes, verify:

### Features
- [ ] Does this feature exist in the codebase?
- [ ] Is the status label accurate?
- [ ] Can I link to the implementation?
- [ ] Are limitations documented?
- [ ] Are dependencies documented?

### APIs
- [ ] Does this endpoint exist?
- [ ] Do all parameters match the code?
- [ ] Do all response fields exist?
- [ ] Are authentication requirements correct?
- [ ] Can I link to the route handler?

### Database
- [ ] Does this entity exist?
- [ ] Do all fields exist with correct types?
- [ ] Are all constraints documented?
- [ ] Can I link to the schema?
- [ ] Are relationships correct?

### Architecture
- [ ] Does the diagram reflect actual systems?
- [ ] Are all components real?
- [ ] Are data flows accurate?
- [ ] Can I find implementations for each component?

### Security
- [ ] Are claimed controls actually implemented?
- [ ] Do I identify missing controls?
- [ ] Are threats realistic, not exaggerated?
- [ ] Are no false claims made ("military-grade", "unhackable", etc.)?

### Examples
- [ ] Do code examples work?
- [ ] Can they be copy-pasted into actual projects?
- [ ] Do environment variables exist?
- [ ] Are they tested against actual codebase?

---

## Rule 6: Distinguish Fact, Assumption, and Target

### FACT: Verified and documented

```markdown
**FACT**: The backend uses MongoDB for data storage.

Source: UNILINK-BACKEND package.json, .env.example
```

### ASSUMPTION: Educated guess, not verified

```markdown
**ASSUMPTION**: Most users access UniLink via web browser (not tested, data needed).
```

### TARGET: What we plan to achieve

```markdown
**TARGET**: Support 10,000 concurrent users by end of 2026.

Current capacity: UNKNOWN
Estimated gap: TBD
```

Always label which is which. Never present assumptions as facts.

---

## Rule 7: Version Everything

### API versions

```markdown
## POST /api/posts (v1)

> Status: IMPLEMENTED
> Last verified: 2026-09-03
> Since version: 1.0.0

Create a new post.
```

### Breaking changes

```markdown
## Breaking Change: v1 → v2

**What changed**: The `/feed` endpoint has been moved to `/posts`.

**Migration path**:
- Old: `GET /api/feed` → HTTP 308 Permanent Redirect to `GET /api/posts`
- Timeline: Deprecated 2026-09-03, removed 2026-12-03

See [`15-RELEASES/CHANGELOG.md`](../15-RELEASES/CHANGELOG.md) for details.
```

---

## Rule 8: Link Everything

### Cross-reference related docs

```markdown
Related:
- [`02-FEATURES/POSTS.md`](../02-FEATURES/POSTS.md) — How the feed works
- [`04-DATABASE/POSTS.md`](../04-DATABASE/POSTS.md) — Post entity schema
- [`05-API/POSTS-ENDPOINTS.md`](../05-API/POSTS-ENDPOINTS.md) — Post API endpoints
- [`06-AUTH-SECURITY/AUTHORIZATION.md`](../06-AUTH-SECURITY/AUTHORIZATION.md) — Who can create posts
```

### Link to code repositories

```markdown
[Frontend](https://github.com/Bryanna-21/UNILINK-FRONTEND) |
[Backend](https://github.com/Bryanna-21/UNILINK-BACKEND) |
[Admin Panel](https://github.com/Bryanna-21/UNILINK-ADMIN-PANEL)
```

---

## Rule 9: Keep Diagrams Current

### Use Mermaid for version control

Don't use PNG/JPG screenshots — use Mermaid so diagrams can be edited and versioned:

```mermaid
flowchart TD
    Student[Student]
    Student -->|Login| Auth[Authentication]
    Auth -->|Token| API[Backend API]
    API -->|Query| DB[(Database)]
```

### Update diagrams when architecture changes

If you add a new service or change data flow:
1. Update the Mermaid diagram
2. Update the explanation
3. Note the change in git

---

## Rule 10: Respond to Contradictions

### If documentation contradicts code:

1. **Trust the code** — The code is the actual system
2. **Update documentation** — Make it match the code
3. **Note the change** — Explain why it was wrong
4. **Check for impact** — Did other docs reference the old version?
5. **Fix those too** — Update all affected documentation

**Example:**
```markdown
## Change: Authentication Status Field Removed

Previously documented as `"status": "active"` in user objects.

**What changed**: The status field was removed in v1.2.0 (2026-08-15).

**Why**: User status is now tracked via `suspended` (boolean) and `deleted` (boolean) fields for better clarity.

**Migration**: Code using `status` field should switch to checking `suspended` and `deleted`.

Source:
- https://github.com/Bryanna-21/UNILINK-BACKEND/blob/main/CHANGELOG.md#v120
- https://github.com/Bryanna-21/UNILINK-BACKEND/blob/main/src/models/User.js#L30-L40
```

---

## Rule 11: Keep Roadmap Realistic

### PLANNED features must be achievable

**Bad roadmap:**
```markdown
UniLink will have:
- AI tutoring (unlimited)
- Video streaming (HD, 4K)
- Instant translation (100+ languages)
- Full blockchain integration
- Quantum security
```

→ Too ambitious, not credible.

**Good roadmap:**
```markdown
## Planned Features (Q4 2026)

**High priority (MVP):**
- Native mobile app (iOS)
- Advanced search filters

**Medium priority:**
- Video assignment submissions
- Premium analytics dashboard

**Low priority / Research phase:**
- Recommendation engine
- ML content moderation
```

### Be honest about resource constraints

```markdown
**Note**: The current team consists of 1 developer. Roadmap timelines are estimates and subject to change based on available resources.
```

---

## Rule 12: Document Limitations

### Every feature has limits. Document them.

**Good:**
```markdown
## Limitations

- Maximum file upload size: 50MB
- Maximum concurrent users per course chat: 200
- AI study assistant: 10 requests per day per user (rate limited)
- Past papers: Only PDF format supported (not scanned images)
```

**Bad:**
```markdown
UniLink supports unlimited uploads and unlimited concurrent users.
```

→ Always document actual constraints.

---

## Rule 13: Date Everything

### Always include "Last verified" date

```markdown
> Last verified: 2026-09-03
```

This tells readers how fresh the information is.

### Use ISO 8601 format

- ✅ 2026-09-03
- ❌ Sept 3, 2026
- ❌ 09/03/26
- ❌ 03-09-2026

---

## Rule 14: Test Before Documenting

### For APIs

Don't document API endpoints from the spec — test them:
1. Make the actual request
2. Verify parameters work
3. Verify response format
4. Verify error codes
5. Document what you found

### For database

Don't guess schema — inspect actual code:
1. Open the model/schema file
2. Check for recent changes
3. Verify field types
4. Check for validation rules
5. Document exactly what you see

### For features

Test the feature yourself:
1. Set up development environment
2. Perform the documented workflow
3. Check results match documentation
4. Note any issues or missing steps

---

## Rule 15: Templates for Consistency

### Use templates in [`templates/`](./templates/)

- [`FEATURE-TEMPLATE.md`](./templates/FEATURE-TEMPLATE.md) — For new features
- [`API-ENDPOINT-TEMPLATE.md`](./templates/API-ENDPOINT-TEMPLATE.md) — For API docs
- [`DATABASE-ENTITY-TEMPLATE.md`](./templates/DATABASE-ENTITY-TEMPLATE.md) — For database schema
- [`ADR-TEMPLATE.md`](./templates/ADR-TEMPLATE.md) — For decisions

Templates ensure consistency across the documentation.

---

## Violation Consequences

If documentation is found to be:

### Inaccurate (contradicts code)
→ Document must be updated immediately
→ If contributed externally, PR must be revised
→ If repeated pattern, contributor access may be reviewed

### Incomplete (missing sources)
→ Document is flagged as UNKNOWN
→ Contributor must find and add sources
→ Document cannot be merged without sources

### With secrets exposed
→ **CRITICAL** — Immediate action required
→ Secrets must be rotated
→ History must be rewritten if possible
→ Incident report must be filed

### With fictional features
→ Feature must be re-marked PLANNED
→ Contributor must review AGENTS.md and DOCUMENTATION-RULES.md
→ Repeated violations result in access removal

---

## Review Process

### Before merging documentation changes

1. **Accuracy check** → Does it match the code?
2. **Source check** → Are sources linked?
3. **Status check** → Are status labels correct?
4. **Audit check** → Does it pass the audit checklist?
5. **Link check** → Are cross-references valid?
6. **Secret check** → Are no secrets exposed?
7. **Test check** → Are code examples tested?

### Who can review

- ✅ Any developer (core or external)
- ✅ Subject matter experts
- ⚠️ Product managers (confirm feature status)
- ✅ Maintainers (final approval)

### Review checklist

- [ ] Status label is accurate
- [ ] Documentation matches code
- [ ] Sources are provided and accurate
- [ ] No secrets exposed
- [ ] No fictional features claimed
- [ ] All examples are tested
- [ ] Links are valid
- [ ] Diagrams are current
- [ ] Related docs are linked
- [ ] Changes are documented in CHANGELOG

---

## Annual Audit

Once per year (or after major release):

1. Audit all documentation against code
2. Update status labels where needed
3. Verify all source links
4. Test all API examples
5. Update all dated information
6. Report findings
7. Create issues for outdated sections

---

## Questions?

If these rules are unclear:

1. Check this document again
2. Review existing documentation for examples
3. Ask maintainers
4. Open an issue

Better to ask than to create bad documentation.
