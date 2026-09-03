# Instructions for AI Coding Agents

> This document instructs AI agents (like GitHub Copilot, Claude, etc.) how to safely work with the UniLink ecosystem using this documentation.

---

## Golden Rules

### 1. Documentation is the Source of Truth

Always read documentation **before** writing code. Never assume a feature exists based on requirements or roadmaps — check the documented implementation status.

### 2. Status Labels Matter

Before modifying or depending on a feature:

- **IMPLEMENTED** → The feature works. Use it confidently.
- **PARTIALLY IMPLEMENTED** → The feature is incomplete. Review limitations.
- **PLANNED** → The feature does NOT exist yet. Do not reference it in code.
- **DEPRECATED** → The feature has been removed. Do not use it.
- **UNKNOWN** → Information is missing. Flag it and ask.

### 3. Never Invent

Do NOT invent:
- API endpoints that don't exist
- Database fields that don't exist
- Security controls that haven't been implemented
- Functionality that isn't in the roadmap

If something is missing, ask first. The worst code is code that assumes.

### 4. Inspect Before You Modify

Before changing any system:

1. Read the relevant architecture documentation
2. Find the actual implementation in the repository
3. Understand how it's currently used
4. Check for dependent systems
5. Review the ADR (Architecture Decision Record) for that component

### 5. Update Documentation When Code Changes

If you change the code, you MUST update documentation:

- Update status labels and dates
- Update affected architecture docs
- Create or update ADRs for significant decisions
- Update API documentation if endpoints change
- Update database documentation if schema changes

Stale documentation is worse than no documentation.

---

## Your Workflow

### Step 1: Understand the Requirement

Read what you're being asked to build. Is it:
- A feature? → Go to [`02-FEATURES/`](./02-FEATURES/)
- An API change? → Go to [`05-API/`](./05-API/)
- A database change? → Go to [`04-DATABASE/`](./04-DATABASE/)
- An auth change? → Go to [`06-AUTH-SECURITY/`](./06-AUTH-SECURITY/)
- An infrastructure change? → Go to [`09-INFRASTRUCTURE/`](./09-INFRASTRUCTURE/)

### Step 2: Check Implementation Status

Read the status header. Is the feature:

- ✅ **IMPLEMENTED** → Proceed to Step 3
- 🟨 **PARTIALLY IMPLEMENTED** → Read limitations carefully. Proceed to Step 3 but respect boundaries.
- 📅 **PLANNED** → STOP. You cannot implement planned features. Flag the request.
- ❌ **DEPRECATED** → STOP. Do not use deprecated code.

### Step 3: Read the Architecture

Read [`03-ARCHITECTURE/SYSTEM-ARCHITECTURE.md`](./03-ARCHITECTURE/SYSTEM-ARCHITECTURE.md) first.

Then read the specific architecture for your component:
- Frontend? → Read [`08-FRONTEND/`](./08-FRONTEND/)
- Backend? → Read [`03-ARCHITECTURE/BACKEND-ARCHITECTURE.md`](./03-ARCHITECTURE/BACKEND-ARCHITECTURE.md)
- Database? → Read [`04-DATABASE/DATABASE-ARCHITECTURE.md`](./04-DATABASE/DATABASE-ARCHITECTURE.md)

### Step 4: Find the Source

Every documentation section lists its source repository and file paths. Go to the actual code:

```markdown
Source:
- Bryanna-21/UNILINK-BACKEND
- src/models/User.js (line 1-50)
- src/routes/auth.routes.js (line 1-40)
```

Open these files and understand the current implementation.

### Step 5: Check for Dependencies

Before modifying a system, find what depends on it:

- Does it affect authentication? → Check [`06-AUTH-SECURITY/`](./06-AUTH-SECURITY/)
- Does it affect the database? → Check [`04-DATABASE/`](./04-DATABASE/)
- Does it affect APIs? → Check [`05-API/`](./05-API/)
- Does it affect the frontend? → Check [`08-FRONTEND/`](./08-FRONTEND/)

Read the "dependencies" section in each relevant document.

### Step 6: Check the ADR

Read [`16-DECISIONS/`](./16-DECISIONS/) to find Architecture Decision Records related to your component.

If there's an ADR, understand:
- Why the decision was made
- What alternatives were considered
- Why they were rejected

Do not re-open settled decisions without explicit instruction.

### Step 7: Check for Security

Before implementing anything that touches:
- User data
- Authentication
- Authorization
- File uploads
- Database operations

Read [`06-AUTH-SECURITY/SECURITY-MODEL.md`](./06-AUTH-SECURITY/SECURITY-MODEL.md).

Ask yourself:
- Is this change secure?
- Does it expose user data?
- Does it bypass authorization?
- Are inputs validated?
- Could it be exploited?

### Step 8: Implement

Now you can implement. But remember:

- **Write tests** → See [`11-TESTING/`](./11-TESTING/)
- **Follow patterns** → Match the existing code style
- **Use the development setup** → See [`10-DEVELOPMENT/DEVELOPMENT-SETUP.md`](./10-DEVELOPMENT/DEVELOPMENT-SETUP.md)
- **Test thoroughly** → See [`11-TESTING/`](./11-TESTING/)

### Step 9: Update Documentation

After implementation, update documentation:

1. **Update status** → Change PLANNED to IMPLEMENTED
2. **Update dates** → Set "Last verified" to today
3. **Add sources** → Include file paths and line numbers
4. **Update architecture** → Reflect any changes to system flow
5. **Create/update ADR** → If you made a significant decision
6. **Run audit** → See [`DOCUMENTATION-RULES.md`](./DOCUMENTATION-RULES.md)

### Step 10: Create a Pull Request

Include in your PR:
- Code changes
- Documentation updates
- Updated ADRs or architecture docs
- Link to relevant feature documentation

---

## Red Flags: When to STOP

If you encounter any of these, STOP and ask before proceeding:

### 🛑 Feature is PLANNED

```markdown
> Status: PLANNED
```

You cannot implement planned features. That's for the product team to decide when/how to build.

### 🛑 Feature is DEPRECATED

```markdown
> Status: DEPRECATED
```

Do not use deprecated code. Find the replacement or raise an issue.

### 🛑 Documentation says UNKNOWN

```markdown
Implementation status: UNKNOWN
```

The documentation is incomplete. Before modifying, verify against the actual code.

### 🛑 Contradictions in Documentation

If the documentation contradicts the code:
1. Trust the code
2. Update the documentation
3. Flag the contradiction

### 🛑 No Source Listed

If documentation has no source links, it's incomplete. Find the source code before proceeding.

### 🛑 Security Concerns

If you think the documented approach is insecure:
1. Read [`06-AUTH-SECURITY/SECURITY-MODEL.md`](./06-AUTH-SECURITY/SECURITY-MODEL.md)
2. Check existing security tests
3. Flag the concern before implementing

### 🛑 Breaking Changes

If your change would break existing APIs, database queries, or user workflows:
1. Do not proceed without approval
2. Check for deprecation strategies in [`15-RELEASES/`](./15-RELEASES/)
3. Create an ADR explaining the break and migration path

---

## Common Scenarios

### Scenario 1: Add a New API Endpoint

1. Read [`05-API/API-OVERVIEW.md`](./05-API/API-OVERVIEW.md)
2. Check [`05-API/API-EXAMPLES.md`](./05-API/API-EXAMPLES.md) for patterns
3. Verify database entities exist in [`04-DATABASE/`](./04-DATABASE/)
4. Check authentication requirements in [`06-AUTH-SECURITY/AUTHENTICATION.md`](./06-AUTH-SECURITY/AUTHENTICATION.md)
5. Implement the endpoint
6. Update [`05-API/`](./05-API/) with new endpoint documentation
7. Add tests in [`11-TESTING/API-TESTS.md`](./11-TESTING/API-TESTS.md)
8. Update CHANGELOG in [`15-RELEASES/CHANGELOG.md`](./15-RELEASES/CHANGELOG.md)

### Scenario 2: Modify the Database Schema

1. Read [`04-DATABASE/DATABASE-SCHEMA.md`](./04-DATABASE/DATABASE-SCHEMA.md)
2. Find the entity you're modifying
3. Check what depends on it in other documentation
4. Create a migration plan
5. Create an ADR explaining the change
6. Update database documentation with new schema
7. Update affected API documentation
8. Create/update migration scripts
9. Test thoroughly with existing data

### Scenario 3: Add Authentication to an Endpoint

1. Read [`06-AUTH-SECURITY/AUTHENTICATION.md`](./06-AUTH-SECURITY/AUTHENTICATION.md)
2. Read [`06-AUTH-SECURITY/AUTHORIZATION.md`](./06-AUTH-SECURITY/AUTHORIZATION.md)
3. Check what roles are documented in [`06-AUTH-SECURITY/RBAC.md`](./06-AUTH-SECURITY/RBAC.md)
4. Implement using existing auth middleware
5. Test with different roles
6. Update API documentation to show auth requirements
7. Update security documentation if adding new roles

### Scenario 4: Fix a Bug

1. Understand the feature with documentation
2. Find the bug in source code
3. Fix it
4. Create tests that catch the bug
5. Verify the fix doesn't break other features (check dependencies)
6. Update documentation if the fix changes behavior
7. Note the fix in the CHANGELOG

### Scenario 5: Add a New Feature

1. Check if it's PLANNED or documented as IMPLEMENTED/PARTIALLY IMPLEMENTED
2. If PLANNED, you need explicit approval to build it
3. If not documented, create documentation first (following templates in [`templates/`](./templates/))
4. Implement following the architecture
5. Write tests
6. Update all affected documentation
7. Create an ADR if it's a significant architectural decision

---

## Documentation is Alive

Documentation is NOT:
- A spec you write once and ignore
- A archive of past decisions
- A performance burden

Documentation IS:
- A living system that evolves with code
- A contract between developers about what's safe
- A time-saver that prevents broken assumptions

Every code change should have a documentation change. If you're changing code and documentation doesn't change, something is wrong.

---

## Questions?

If this guidance is unclear or contradicts the code:

1. Check the actual repositories first
2. Read the ADRs in [`16-DECISIONS/`](./16-DECISIONS/)
3. Open an issue linking to the contradiction
4. Ask the maintainers

Better to ask than to guess. Guesses create bugs.
