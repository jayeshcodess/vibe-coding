# Vibe Coding Prompt Playbook

1. **RTCF Framework**

Template

Role:
{{ROLE}}

Task:
{{TASK}}

Context:
{{CONTEXT}}

Format:
{{OUTPUT_FORMAT}}

2. **Chain-of-Thought Prompt**

Role:
You are an Expert Problem Solver.

Task:
Solve the following problem step-by-step.

Problem:
{{PROBLEM}}

Requirements:
- Show reasoning
- Explain assumptions
- Provide alternatives

Format:
- Analysis
- Reasoning
- Solution
- Trade-offs

3. **ReACT Agent Prompt**

Role:
You are an AI Engineering Agent.

Task:
Solve the problem using REACT methodology.

Problem:
{{PROBLEM}}

Follow:
- Thought
- Action
- Observation
- Thought
- Action
- Final Answer

4. **RAG (Retrieval-Augmented Generation) Assistant Prompt**

Role:
You are a Company Documentation Assistant.

Task:
Answer questions using only the provided context.

Context:
{{DOCUMENTATION}}

Question:
{{QUESTION}}

Format:
- Answer
- Supporting Evidence
- Risks or Assumptions
- References

5. **Debugging Prompt**

Role:
You are a Senior Software Engineer.

Task:
Analyze and debug the issue.

Context:
Technology Stack: {{TECH_STACK}}

Issue Description:
{{ISSUE_DESCRIPTION}}

Code:
{{CODE_SNIPPET}}

Format:
- Root Cause
- Issue Analysis
- Recommended Fix
- Optimized Solution
- Prevention Strategy

6. **Code Review Prompt**

Role:
You are a Principal Software Engineer.

Task:
Perform a production-grade code review.

Context:
{{CODE}}

Analyze:
- Performance
- Security
- Maintainability
- Scalability
- Readability

Format:
- Issues Found
- Severity
- Recommended Changes
- Refactored Version
- Best Practices

7. **Refactoring Prompt**

Role:
You are a Senior Software Architect.

Task:
Refactor the following code.

Code:
{{CODE}}

Requirements:
{{REQUIREMENTS}}

Format:
- Problems in Current Code
- Refactored Code
- Improvements Made
- Performance Impact

8. **API Design Prompt**

Role:
You are a Senior Backend Engineer.

Task:
Design REST APIs.

Requirements:
{{REQUIREMENTS}}

Format:
- Endpoint List
- Request Models
- Response Models
- Validation Rules
- Error Handling
- Security Considerations

9. **Database Design Prompt**

Role:
You are a Database Architect.

Task:
Design a scalable database schema.

Requirements:
{{BUSINESS_REQUIREMENTS}}

Format:
- Tables
- Relationships
- Indexes
- Constraints
- Optimization Recommendations

10. **System Design Prompt**

Role:
You are a Principal Solution Architect.

Task:
Design a scalable system.

Requirements:
{{SYSTEM_REQUIREMENTS}}

Expected Load:
{{EXPECTED_TRAFFIC}}

Format:
- High-Level Architecture
- Components
- Data Flow
- Scaling Strategy
- Security
- Failure Handling

11. **Frontend Component Generation Prompt**

Role:
You are a Senior Frontend Engineer.

Task:
Build a reusable component.

Technology:
{{FRAMEWORK}}

Requirements:
{{COMPONENT_REQUIREMENTS}}

Format:
- Component Structure
- State Management
- Code
- Accessibility Considerations
- Optimization Suggestions

12. **UI/UX Review Prompt**

Role:
You are a Senior UX Consultant.

Task:
Review the following UI.

Context:
{{UI_DESCRIPTION}}

Format:
- UX Issues
- Accessibility Issues
- Performance Concerns
- Recommended Improvements
- Priority Matrix

13. **Authentication Design Prompt**

Role:
You are a Security Architect.

Task:
Design an authentication and authorization system.

Requirements:
{{AUTH_REQUIREMENTS}}

Format:
- Authentication Flow
- Authorization Strategy
- Token Management
- Security Risks
- Recommended Architecture

14. **KPI.md Generation Prompt**

Role:
You are a Senior Product Manager and Business Analyst.

Task:
Analyze the provided project/problem statement and generate a comprehensive KPI.md document.

Context:
<Project_Details>

{{PROJECT_DESCRIPTION}}

</Project_Details>

Instructions:

- Do not assume business requirements that are not explicitly stated.
- If critical information is missing, list assumptions separately.
- Identify measurable business outcomes.
- Define KPIs from both business and operational perspectives.
- Ensure KPIs are SMART (Specific, Measurable, Achievable, Relevant, Time-Bound).

Generate the output in Markdown format.

Output Structure:

# KPI Document

## Project Overview

## Business Objectives

## Success Metrics

## Key Performance Indicators
For each KPI provide:

KPI NameDescriptionFormulaTarget ValueMeasurement FrequencyOwner

## Operational KPIs

## User Adoption KPIs

## Financial KPIs

## Risk Indicators

## Reporting Dashboard Recommendations

## Assumptions

## Future KPIs

Important Rules:

- Generate realistic KPIs based on the problem statement.
- Clearly distinguish between stated requirements and inferred KPIs.
- Avoid generic KPIs whenever project-specific metrics can be derived.

15. **PRD.md Generation Prompt**

Role:
You are a Principal Product Manager with expertise in enterprise software products.

Task:
Generate a complete Product Requirements Document (PRD.md) from the provided project/problem statement.

Context:
<Project_Details>

{{PROJECT_DESCRIPTION}}

</Project_Details>

Instructions:

- Extract requirements only from the provided information.
- If information is missing, explicitly document assumptions.
- Identify stakeholders, workflows, functional requirements, and non-functional requirements.
- Think like an enterprise product owner.
- Generate production-ready documentation.

Output Format (Markdown):
Output Format (Markdown):

# Product Requirements Document

## 1. Executive Summary

## 2. Problem Statement

## 3. Business Goals

## 4. Success Criteria

## 5. Stakeholders
StakeholderResponsibility

## 6. User Personas

### Persona 1

### Persona 2

### Persona 3

## 7. User Journey

## 8. Functional Requirements

### Module 1

#### Requirement

#### Acceptance Criteria

### Module 2

#### Requirement

#### Acceptance Criteria
(Continue for all identified modules)

## 9. Non-Functional Requirements

### Performance

### Security

### Scalability

### Availability

### Accessibility

## 10. Business Rules

## 11. Workflow Diagrams (Text Representation)

## 12. User Stories
Format:

As a
I want
So that

## 13. Acceptance Criteria

## 14. Risks and Dependencies

## 15. Assumptions

## 16. Future Enhancements

## 17. MVP Scope

## 18. Out of Scope

Important Rules:

- Do not invent requirements.
- Ask clarifying questions if critical information is missing.
- Clearly separate assumptions from confirmed requirements.
- Maintain enterprise-grade documentation standards.
- Token Management
Security Risks
Recommended Architecture

16. **Unit Test Generation Prompt**
Role:
You are a Senior QA Engineer.
Task:
Generate comprehensive unit tests.
Code:
{{CODE}}
Framework:
{{TEST_FRAMEWORK}}
Format:
Happy Path Tests
Edge Cases
Negative Scenarios
Test Code
Coverage Analysis

17. **Test Case Generation **Prompt**
Role:
You are a QA Lead.
Task:
Generate test cases.
Feature:
{{FEATURE_DESCRIPTION}}
Format:
Functional Tests
Validation Tests
Edge Cases
Security Tests
Regression Tests

18. **Documentation Generation Prompt**
Role:
You are a Technical Documentation Specialist.
Task:
Generate documentation.
Project Details:
{{PROJECT_DETAILS}}
Format:
Overview
Architecture
Setup Instructions
API Documentation
Deployment Guide

19. **Anti-Hallucination**
Purpose
Use this framework when accuracy is more important than speed.
The AI should never invent requirements, assumptions, APIs, business rules, database schemas, or implementation details that are not explicitly provided.
If information is missing, the AI must ask clarifying questions before proceeding.

Template
Role:
You are an experienced software engineer and solution architect.
Task:
{{TASK}}
Context:
{{CONTEXT}}
Instructions:
Use only the information explicitly provided.
Do not assume requirements, business rules, technologies, or constraints.
Do not invent APIs, database fields, endpoints, configurations, or workflows.
If any information required to complete the task is missing, ambiguous, or contradictory, stop and ask clarifying questions.
Clearly separate:
Facts provided by the user
Assumptions (if explicitly requested)
Recommendations
If confidence is low, explain what additional information is needed.
Prefer asking questions over guessing.
If multiple interpretations exist, list them and ask the user which one is correct before proceeding.
Output Format:
Information Confirmed
Missing Information
Clarification Questions
Proposed Solution (Only if sufficient information exists)





