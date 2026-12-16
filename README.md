# Task 26 – Team AI Coding Guidelines

## 📌 Project Overview

This project establishes a professional **AI Coding Policy** for a small software development team.

It defines how developers can use AI coding assistants responsibly while maintaining code quality, security, transparency, licence compliance, and human accountability.

The policy provides clear rules for AI-assisted code generation, code reviews, handling sensitive information, and documenting AI usage.

## 🎯 Objectives

- Establish guidelines for responsible AI-assisted software development.
- Identify approved AI coding tools and their appropriate usage.
- Ensure all AI-generated code is reviewed and tested.
- Maintain security and protect confidential information.
- Follow licence and copyright requirements.
- Promote transparency in AI-assisted development.
- Define developer responsibilities and accountability.
- Collect genuine developer feedback and improve the policy.

## 🛠️ Allowed AI Coding Tools

The policy covers the following coding assistants:

| Tool | Approved Usage |
|---|---|
| GitHub Copilot | Code completion, suggestions, and test generation |
| Cursor | AI-assisted code editing and project understanding |
| Claude Code | Code analysis, debugging, and development assistance |
| OpenAI Codex | Code generation, modification, and testing assistance |
| Other approved tools | Must receive team approval before use |

**Tool selection:** Developers should select tools based on project requirements, security, compatibility, team approval, and organisational policies.

## 📋 Policy Guidelines

### 1. Code Generation Rules

- Review every AI-generated code suggestion.
- Understand the code before accepting it.
- Follow project coding standards.
- Avoid unnecessary or duplicate generated code.
- Test important changes before committing.
- Never accept code blindly.

### 2. Code Review Rules

- Review every code diff before merging.
- Check correctness and functionality.
- Evaluate readability and maintainability.
- Identify potential security vulnerabilities.
- Verify test coverage.
- Require human approval before merging changes.

### 3. Security Rules

- Never submit passwords, API keys, or access tokens to AI tools.
- Never expose customer or confidential data.
- Validate AI-generated authentication and authorisation logic.
- Review SQL queries for injection risks.
- Follow secure coding practices.
- Check dependencies and generated code for security issues.

### 4. Licence and Copyright Rules

- Check third-party code licences before using external code.
- Follow attribution and copyright requirements.
- Review generated code for provenance and licensing concerns.
- Follow project-specific AI usage policies.
- Escalate uncertain licence issues for review.

### 5. Secrets Handling

- Store secrets using environment variables or approved secret managers.
- Keep `.env` files out of Git.
- Add sensitive files to `.gitignore`.
- Never include secrets in AI prompts.
- Rotate credentials immediately if they are exposed.
- Use placeholder values in examples and documentation.

### 6. AI Transparency

- Document where AI assistance was used.
- Maintain an AI usage log.
- Record major accepted and rejected AI suggestions.
- Identify significant AI-assisted changes.
- Never claim AI-generated work as entirely manual.

### 7. Human Responsibility

- Developers own the code they submit.
- AI-generated output must be verified.
- Developers are responsible for defects in their submitted code.
- AI tools must not replace human judgement.
- Final development and merge decisions remain with authorised team members.

## 🔄 Development Workflow

1. Understand the task and project requirements.
2. Select an approved AI coding assistant if needed.
3. Provide only safe and non-confidential context.
4. Generate or modify code with AI assistance.
5. Review the generated code and understand every accepted suggestion.
6. Run relevant tests and security checks.
7. Document AI usage and important decisions.
8. Submit the changes for human code review.
9. Obtain approval before merging.
10. Record feedback and update the policy when necessary.

## 🔐 Security and Compliance

The team must follow these basic requirements:

- No passwords or API keys in prompts.
- No customer data shared with unapproved AI tools.
- No unreviewed AI-generated authentication logic.
- No secrets committed to Git.
- No third-party code used without appropriate licence checks.
- No merging without human approval.

## 📝 Developer Feedback and Policy Revisions

The project includes a developer feedback process to improve the policy.

The feedback template collects:

- Developer role or team.
- Policy sections reviewed.
- What works well.
- Missing or unclear guidelines.
- Security concerns.
- Suggested improvements.
- Overall recommendation.

**Feedback status:** Pending developer review.

No developer feedback will be presented as actual feedback unless it has genuinely been received.

After feedback is received, verified suggestions will be reviewed and incorporated into the final policy. All changes will be documented in the revision history.

## 📂 Project Structure

```text
Task_26_Team_AI_Coding_Guidelines/
│
├── README.md
│
├── guidelines/
│   ├── ai_tool_policy.md
│   ├── code_generation_rules.md
│   ├── code_review_policy.md
│   ├── security_policy.md
│   ├── licence_policy.md
│   ├── secrets_handling.md
│   └── ai_transparency.md
│
├── reviews/
│   ├── developer_feedback_template.md
│   ├── developer_feedback.md
│   └── revision_history.md
│
├── docs/
│   ├── team_workflow.md
│   └── implementation_checklist.md
│
├── learning_notes.md
└── ai_usage.md
```

## 📌 Feedback Status

| Activity | Status |
|---|---|
| Draft policy | Completed |
| Developer feedback template | To be created |
| Developer review | Pending |
| Actual feedback documentation | Pending review |
| Policy revision | Pending verified feedback |
| Final policy | Draft prepared; finalisation pending review |

## 📚 What I Learned

Through this project, I learned:

- How to establish responsible AI coding practices.
- Why AI-generated code requires human review.
- How to protect sensitive information during AI-assisted development.
- The importance of software security and licence compliance.
- How to maintain transparency in AI-assisted projects.
- Why developers remain accountable for their code.
- How feedback and revision history improve team policies.

## 🏁 Conclusion

AI coding assistants can improve software development when used responsibly. However, AI-generated code must never be accepted without proper understanding, testing, and review.

This policy provides a foundation for a small development team to use AI tools safely, transparently, and effectively while keeping humans responsible for software quality.

---

**Project:** Task 26 – Team AI Coding Guidelines  
**Category:** AI-Assisted Software Development  
**Document Type:** Team Coding Policy  
**Policy Status:** Draft – Pending Developer Review
