# 01. Generating Functional Code
This library focuses on "Zero-to-One" development, converting business logic or pseudo-code into executable Python/Node.js scripts.

### Prompt: The Boilerplate Architect
**Goal:** Create a FastAPI endpoint with MongoDB integration.

**Prompt:**
"Act as a Senior Backend Engineer. Create a FastAPI POST endpoint for a 'User Profile' update. 
- **Requirements:** Include data validation using Pydantic.
- **Database:** Provide the logic to update a document in MongoDB using Motor (async).
- **Constraints:** Include error handling for 'User Not Found' (404) and 'Database Timeout' (508).
- **Output:** Provide the Python code and a sample JSON request body."

**Annotation:** This prompt uses *Constraint-Based Masking* to ensure the AI doesn't skip the "unhappy paths" (error handling).