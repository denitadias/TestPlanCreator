---
name: creating-test-plans
description: Generates comprehensive test plans for software projects. Use when the user requests a test strategy, test plan, or test cases for a new or existing feature.
---
# Creating Test Plans

## When to use this skill
- When a user requests a test plan for a new feature.
- When a user wants to define a testing strategy for an application.
- When test cases or edge cases need to be identified for a specific piece of logic.
- During the planning phase of a development task to ensure quality.

## Workflow
1. **[ ] Understand Scope**: Analyze the requirements, codebase, or feature description to understand what needs testing.
2. **[ ] Identify Scenarios**: List happy path, negative path, and boundary/edge case scenarios.
3. **[ ] Select Tools**: Determine the appropriate testing tools (e.g., Jest, Playwright, Selenium) based on the project stack.
4. **[ ] Draft Plan**: Use the `test-plan-template.md` to structure the output.
5. **[ ] Review & Refine**: Validate the test plan against the requirements to ensure coverage.

## Instructions
### 1. Analyzing Requirements
- Read the documentation or code provided by the user.
- Identify the core functionality (Happy Path).
- Identify failure points (Negative Testing).
- Identify limits (Boundary Testing).

### 2. Structuring the Test Plan
The test plan should include:
- **Test Objective**: What are we trying to achieve?
- **Scope**: What is included and what is excluded.
- **Test Environment**: Browsers, OS, Environment variables.
- **Test Categories**: Unit, Integration, E2E, Performance, Security.
- **Detailed Test Cases**:
    - ID
    - Description
    - Pre-conditions
    - Steps
    - Expected Result
    - Priority (High/Medium/Low)

### 3. Progressive Disclosure
- For large projects, focus on high-level strategy in the main response.
- Provide detailed test cases in a separate file if the list exceeds 20 items.

## Resources
- [Test Plan Template](resources/test-plan-template.md)
