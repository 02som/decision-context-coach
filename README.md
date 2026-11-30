# Decision Context Coach

**Understand decisions. Build technical reasoning.**

An AI-powered technical reasoning coach for Jira, built with Atlassian Forge for Codegeist 2026.

## Overview

Decision Context Coach helps developers understand not only what was decided in a project, but also why those decisions were made.

By analyzing Jira issue context, the app identifies technical decisions, potential risks, implementation considerations, and missing information. It then generates a technical question and evaluates the developer's answer to encourage evidence-based reasoning.

The entire workflow takes place directly inside Jira.

## The Problem

Jira issues often describe what needs to be implemented without fully explaining the reasoning behind technical decisions.

This can make it difficult for developers to:

- Understand the rationale behind existing decisions.
- Identify technical risks and missing information.
- Explain implementation choices and trade-offs.
- Develop independent technical reasoning skills.
- Share their understanding with teammates.

Decision Context Coach addresses this gap by transforming Jira issue context into an interactive learning experience.

## Key Features

### 1. AI-Powered Issue Analysis

Analyzes the current Jira issue's title and description using Groq AI.

### 2. Decision Card

Organizes technical context into a structured card containing:

- Technical decision and decision status
- Jira evidence
- AI suggestions
- Potential risks
- Technical considerations
- Missing information

The app distinguishes AI-generated suggestions from information extracted from Jira.

### 3. Technical Question Generation

Generates a context-specific technical question that encourages developers to explain decisions, alternatives, risks, and implementation strategies.

### 4. AI Learning Feedback

Evaluates the developer's answer using three criteria:

| Criterion | Maximum Score |
|---|---:|
| Accuracy | 4 |
| Evidence | 4 |
| Explanation | 4 |
| Total | 12 |

Evaluation levels:

| Score | Level |
|---|---|
| 10–12 | Strong |
| 6–9 | Needs improvement |
| 0–5 | Insufficient |

The evaluation also provides:

- AI feedback
- Suggested improvements
- Unverified claims based on available Jira context

### 5. Save to Jira

Saves the technical analysis, question, user answer, evaluation scores, and feedback as a Jira issue comment.

This allows developers to retain and share their learning outcomes within their existing workflow.

## User Workflow

1. Open a Jira issue.
2. Open the Decision Context Coach panel.
3. Click **Analyze Issue**.
4. Review the generated Decision Card.
5. Answer the technical question.
6. Click **Evaluate Answer**.
7. Review the AI Learning Feedback.
8. Click **Save to Jira**.

## Technical Architecture

```text
Jira Cloud Issue
       |
       v
Forge UI Kit (React)
       |
       v
Forge Resolver
       |
       v
Jira Context Preprocessing
       |
       v
Groq AI
       |
       v
Structured Decision Card
       |
       v
Technical Question
       |
       v
Developer Answer
       |
       v
AI Evaluation and Validation
       |
       v
Learning Feedback
       |
       v
Jira Issue Comment
```

## Tech Stack

| Component | Technology |
|---|---|
| Platform | Atlassian Forge |
| Host Product | Jira Cloud |
| Frontend | React, Forge UI Kit |
| Backend | Forge Resolver, Forge API |
| LLM Provider | Groq |
| AI Model | openai/gpt-oss-20b |
| Language | JavaScript |
| Testing | Node.js Test Runner |
| Version Control | Git, GitHub |

## Implementation Status

The core MVP workflow has been implemented.

| Capability | Status |
|---|---|
| Jira issue context retrieval | Implemented |
| Jira description preprocessing | Implemented |
| Groq API integration | Implemented |
| Structured JSON validation | Implemented |
| AI-generated Decision Card | Implemented |
| Technical question generation | Implemented |
| Developer answer input | Implemented |
| AI-powered answer evaluation | Implemented |
| Evidence-aware feedback | Implemented |
| Jira comment saving | Implemented |
| API error and timeout handling | Implemented |
| Automated unit tests | Implemented |
| English user interface | Implemented |

## Evaluation Design

The answer evaluation system uses a structured rubric and validated AI responses.

The evaluation prompt includes safeguards for:

- Answers that do not attempt to address the question.
- Unsupported claims about the project.
- Instructions embedded in user answers.
- Incomplete or truncated Jira descriptions.
- Invalid or malformed AI responses.

Scores are intended as learning feedback rather than authoritative assessments of developer ability or code correctness.

## Repository Structure

```text
decision-context-coach/
├── docs/
├── scripts/
├── src/
│   ├── analysis/
│   ├── evaluation/
│   ├── frontend/
│   │   └── main-ui-kit/
│   │       └── jira-issue-panel.jsx
│   └── resolvers/
│       ├── jira-issue-panel.js
│       └── jira-description.js
├── static/
│   └── icons/
├── test/
├── .env.example
├── .gitignore
├── manifest.yml
├── package.json
└── README.md
```

## Getting Started

### Prerequisites

- Git
- Node.js 22 or 24
- npm
- Atlassian account
- Jira Cloud site
- Atlassian Forge CLI
- Groq API key

### 1. Clone the Repository

```bash
git clone https://github.com/02som/decision-context-coach.git
cd decision-context-coach
npm install
```

### 2. Install Forge CLI

```bash
npm install -g @forge/cli
forge login
```

### 3. Configure the Groq API Key

For an authorized Forge development environment:

```bash
forge variables set --encrypt GROQ_API_KEY YOUR_GROQ_API_KEY -e development
```

Never commit API keys or credentials to the repository.

### 4. Run Tests

```bash
npm test
forge lint
```

### 5. Deploy and Install

For authorized contributors with access to the registered Forge app:

```bash
forge deploy -e development
forge install -e development
```

Select the appropriate Jira Cloud site during installation.

External developers should register their own Forge app and configure their own environment before deploying. Do not overwrite the team's shared Forge environment.

Forge apps run inside Jira rather than as standalone websites.

## Security and Responsible AI

Decision Context Coach follows these principles:

- Jira content is treated as untrusted input.
- API keys are stored in Forge environment variables.
- AI responses are validated before being displayed.
- Missing evidence and unsupported claims are explicitly identified.
- AI-generated suggestions are distinguished from Jira evidence.
- Evaluation scores are presented as learning feedback.

Jira issue context and user answers are processed by the external Groq API. Users should avoid submitting sensitive or confidential information unless such processing is authorized.

## Known Limitations

- AI-generated analysis may contain inaccurate or incomplete interpretations.
- Analysis is based on available Jira issue context rather than direct source code inspection.
- Long Jira descriptions may be truncated during preprocessing.
- Groq API rate limits may temporarily interrupt analysis or evaluation.
- Evaluation results may vary between requests.
- Bitbucket and repository-level analysis are outside the current MVP scope.

## Documentation

- [API Contract](docs/api-contract.md)
- [Evaluation Rubric](docs/evaluation-rubric.md)
- [Evaluation Samples](docs/evaluation-samples.md)
- [Jira Preprocessing](docs/jira-preprocessing.md)
- [Jira Verification Report](docs/jira-verification.md)
- [Bitbucket Integration Feasibility](docs/bitbucket-feasibility.md)

## Team Contributions

| Contributor | Responsibility |
|---|---|
| Somin Lee (이소민) | LLM integration, Jira issue analysis, Decision Cards, technical question generation, application integration, deployment, UI implementation, demos, and submission |
| Kim Songheon (김송헌) | Answer evaluation rubric, AI evaluation prompts, structured feedback, evidence safeguards, and evaluator tests |
| Kyeongseo Park (박경서) | Jira context preprocessing, test issues, evidence validation, and Bitbucket integration feasibility |
| Kang Seongyun (강성윤) | Original project idea, concept proposal, and initial service ideation |
| Hyunju Oh (오현주) | User flow planning, 27-screen development handoff, and user flow design documentation |

## Future Improvements

Potential extensions beyond the current MVP include:

- Bitbucket and repository context integration.
- Source code evidence and technical decision traceability.
- Improved AI response consistency and evidence verification.
- Enhanced API rate-limit handling.
- Follow-up questions and personalized learning workflows.

## Project Information

- Competition: Codegeist 2026
- Project: Decision Context Coach
- Platform: Atlassian Forge
- Repository: https://github.com/02som/decision-context-coach

## License

No open-source license has been specified yet. Please contact the repository owner before redistributing or reusing the code.


