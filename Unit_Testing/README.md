# 04. Automated Unit Testing
This library automates the creation of robust test suites using PyTest or Unittest frameworks.

### Prompt: The Edge Case Sentinel
**Goal:** Generate comprehensive coverage for a specific business logic function.

**Prompt:**
"Given the following Python function [Insert Function], generate a PyTest suite.
- **Coverage:** Include 3 'Happy Path' tests, 2 'Boundary Value' tests (e.g., empty strings or max integers), and 2 'Negative' tests (expecting exceptions).
- **Mocks:** Use `unittest.mock` to simulate a database connection.
- **Docstrings:** Ensure every test has a comment explaining what it is validating."

**Annotation:** Using the *Sentinel* persona ensures the AI looks for "Boundary Values," which are often missed by manual test writing.
