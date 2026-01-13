# ⚙️ Backend Development Prompts

## 🎯 Purpose
To generate secure APIs, efficient methods, and database schemas.

## ⚡ Copy-Paste Prompt: API Endpoint

```markdown
Act as a Backend Architect. Create a REST API endpoint for [FEATURE].

**Language/Framework**: [TECH_STACK] (e.g., Node.js Express, Python serverless)
**Method**: [HTTP_METHOD] (GET, POST, etc.)
**Input**: Expects JSON body: [INPUT_JSON_STRUCTURE]
**Logic**:
1. Validate input using [VALIDATION_LIB].
2. [BUSINESS_LOGIC_STEP_1]
3. [BUSINESS_LOGIC_STEP_2]
4. Return JSON response.

Requirements:
- Handle errors with appropriate HTTP status codes (200, 400, 500).
- Add clear comments.
- Secure against basic injection attacks.
```

## ⚡ Copy-Paste Prompt: Database Schema

```markdown
Act as a Database Administrator. Design a schema for a [APP_TYPE].

**Database**: [DB_TYPE] (e.g., PostgreSQL, MongoDB)
**Entities**:
- Users (auth details)
- [ENTITY_1]
- [ENTITY_2]

**Relationships**:
- User has many [ENTITY_1].
- [ENTITY_1] belongs to [ENTITY_2].

Output the SQL (or Prisma schema) code to create these tables with proper indexes for performance.
```

## 🔧 Variables to Customize
*   `[FEATURE]`: "User Login", "Create Order", "Search Items".
*   `[INPUT_JSON_STRUCTURE]`: Describe keys like `{ "email": "string", "password": "string" }`.

## 💡 Pro Tips
*   **Validation**: Always insist on input validation (Zod, Joi, Pydantic) to prevent bugs during the demo.
*   **Mocking**: If the DB isn't ready, ask for a version of the API that returns "hardcoded mock data".
