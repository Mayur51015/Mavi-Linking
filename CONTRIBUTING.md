# Contributing to EduTalentX

First of all, thank you for your interest in contributing to **EduTalentX!** 🚀

EduTalentX is an education, skills, intelligence and career development platform designed to connect students, developers, faculty, institutions and recruiters through a unified ecosystem.

We welcome contributors participating in **Social Winter of Code (SWoC) 2027**, as well as developers interested in improving the project through meaningful open-source contributions.

Whether you are fixing a bug, improving the user interface, adding a new feature, enhancing performance or improving documentation, your contributions are valuable.

Please read these guidelines before submitting an issue or pull request.

---

## 📌 Table of Contents

1. About the Project
2. Getting Started
3. Contribution Workflow
4. Issue Assignment Guidelines
5. Development Guidelines
6. Branch Naming Convention
7. Commit Message Convention
8. Pull Request Guidelines
9. SWoC Contributor Rules
10. AI-Assisted Contributions
11. Code Quality and Testing
12. Feature Development Guidelines
13. Security Guidelines
14. Code of Conduct
15. Getting Help

---

## 1. About the Project

**EduTalentX — Education, Skills, Intelligence & Hiring**

EduTalentX aims to provide a unified platform for:

- Student profiles and developer portfolios.
- Skills development and learning resources.
- Career opportunities and internships.
- Recruiter and employer management.
- Faculty and institution management.
- Career intelligence and opportunity recommendations.
- AI-powered career assistance.

The platform uses a role-based architecture with different workspaces for students, recruiters, faculty, institution administrators, platform administrators, super administrators and platform owners.

Contributors are encouraged to explore the existing codebase and understand the project architecture before implementing changes.

---

## 2. Getting Started

### Prerequisites

Make sure you have the following installed:

- Node.js
- npm
- Git
- MongoDB or an authorized development database
- Visual Studio Code or another code editor
- A GitHub account

### Step 1: Fork the Repository

Fork the EduTalentX repository to your GitHub account.

### Step 2: Clone Your Fork

```bash
git clone https://github.com/YOUR_USERNAME/EduTalentX.git
```

Navigate into the project:

```bash
cd EduTalentX
```

### Step 3: Create a Branch

Create a separate branch for your assigned issue.

```bash
git checkout -b feature/issue-description
```

### Step 4: Install Dependencies

Install the dependencies separately in the frontend and backend directories, following the repository's existing folder structure.

```bash
npm install
```

Repeat this in the relevant application directories if they have separate package files.

### Step 5: Configure Environment Variables

Check the existing environment example files.

Create local environment files containing your development configuration.

**Important:** Never commit `.env` files, database credentials, API keys, JWT secrets or other sensitive information.

### Step 6: Run the Project

Use the development commands defined in the relevant frontend and backend `package.json` files.

Verify that the application starts correctly before making changes.

---

## 3. Contribution Workflow

Follow this workflow for every contribution:

1. Explore the repository and understand its architecture.
2. Read the README and existing project documentation.
3. Browse the open GitHub issues.
4. Identify an issue that matches your skills and interests.
5. Comment on the issue with your proposed implementation approach.
6. Wait for maintainer approval and assignment.
7. Fork the repository and create a separate branch.
8. Implement the assigned task.
9. Test your changes locally.
10. Commit and push your changes.
11. Open a pull request against the repository's designated target branch.
12. Respond to review feedback and make requested improvements.

**Please do not begin implementation before receiving confirmation from the maintainer.**

---

## 4. Issue Assignment Guidelines

Before working on an issue:

- Check whether the issue is already assigned.
- Review existing pull requests to avoid duplicate work.
- Read the issue description and acceptance criteria carefully.
- Explain your proposed approach in the issue discussion.
- Wait for the maintainer to assign the issue.
- Work only on the approved scope.

### Example assignment request

```text
Hello Maintainer!

I would like to contribute to this issue under SWoC 2027.

I have reviewed the issue description and understand the expected functionality.

My proposed approach is to implement the required changes while following the existing project architecture and maintaining compatibility with existing features.

Please assign this issue to me if it is available.

Thank you!
```

If you cannot continue working on an assigned issue, inform the maintainer as early as possible.

---

## 5. Development Guidelines

Please follow these guidelines while developing EduTalentX:

### Frontend

- Use the existing React and Vite architecture.
- Follow the established component structure.
- Use Tailwind CSS according to existing styling conventions.
- Create reusable components wherever appropriate.
- Ensure responsive layouts for mobile, tablet and desktop.
- Maintain consistent typography, spacing and visual hierarchy.
- Include loading, error, empty and success states.
- Avoid unnecessary dependencies.

### Backend

- Follow the existing Node.js and Express architecture.
- Use the existing API structure and middleware.
- Validate incoming request data.
- Handle errors appropriately.
- Enforce authentication and role-based authorization.
- Avoid exposing sensitive information in API responses.
- Follow the existing MongoDB and Mongoose conventions.

### Database

- Follow existing schema conventions.
- Preserve existing records and relationships.
- Avoid destructive database operations.
- Use safe migrations when schema changes are necessary.
- Add appropriate indexes where required.

---

## 6. Branch Naming Convention

Use descriptive branch names.

| Contribution Type | Branch Naming |
|---|---|
| New feature | `feature/feature-name` |
| Bug fix | `fix/bug-description` |
| UI enhancement | `ui/improvement-name` |
| Documentation | `docs/documentation-name` |
| Performance | `perf/optimization-name` |
| Refactoring | `refactor/module-name` |

Examples:

```bash
feature/opportunity-hub
fix/login-validation
ui/student-dashboard
docs/contribution-guidelines
```

Follow any additional branch requirements specified by the maintainers.

---

## 7. Commit Message Convention

Write meaningful commit messages describing your changes.

Recommended format:

```text
type: short description
```

Examples:

```bash
git commit -m "feat: add opportunity filtering"
git commit -m "fix: resolve student profile validation"
git commit -m "ui: improve recruiter dashboard layout"
git commit -m "docs: update project documentation"
git commit -m "refactor: improve API error handling"
```

Avoid unclear messages such as:

- `update`
- `changes`
- `final`
- `fix`
- `new code`

---

## 8. Pull Request Guidelines

Before opening a pull request:

- Make sure your changes are related to the assigned issue.
- Verify that the application builds successfully.
- Run relevant tests.
- Resolve merge conflicts.
- Remove unused imports, debugging statements and temporary files.
- Update documentation when necessary.
- Include screenshots or recordings for UI changes.
- Link the issue being resolved.

### Pull Request Description Template

```markdown
## Description

Briefly explain the changes implemented.

## Related Issue

Closes #ISSUE_NUMBER

## Changes Made

- Change 1
- Change 2
- Change 3

## Screenshots

Add screenshots for UI-related changes.

## Testing

- [ ] Application starts successfully.
- [ ] Relevant functionality tested.
- [ ] No existing functionality broken.
- [ ] Responsive layout verified.
- [ ] No console errors introduced.

## Checklist

- [ ] Followed project coding conventions.
- [ ] Tested the implementation locally.
- [ ] Updated documentation where required.
- [ ] No sensitive information committed.
- [ ] PR is limited to the assigned issue.
```

Submit your pull request against the branch specified by the maintainers.

---

## 9. SWoC 2027 Contributor Rules

All contributors participating in SWoC 2027 should follow the official programme guidelines and the additional EduTalentX repository rules.

### General Rules

1. Register through the official SWoC website.
2. Explore participating projects and select an issue that interests you.
3. Read the repository's README and contribution guidelines.
4. Request issue assignment before beginning implementation.
5. Do not work on issues already assigned to other contributors.
6. Avoid duplicate pull requests.
7. Keep contributions focused on the assigned issue.
8. Maintain professional communication with maintainers and other contributors.
9. Respond to review feedback constructively.
10. Follow the official SWoC announcements and programme updates.

### Contribution Quality

- Meaningful contributions are preferred over a high number of low-quality pull requests.
- Every contribution should solve a genuine project requirement.
- Copy-pasted or unrelated code submissions are discouraged.
- Contributors should understand and be able to explain their implementations.
- Pull requests must satisfy the repository's review and testing requirements.

### SWoC Recognition

Acceptance, merging, scoring and certificate eligibility are governed by the official SWoC programme rules.

Please refer to the official programme website for current registration, coding-period, scoring, recognition and participation requirements.

Official website: https://swoc.in/

---

## 10. AI-Assisted Contributions

AI coding tools may be used as development assistants, provided their use follows the official programme rules and project policies.

Examples include:

- ChatGPT
- GitHub Copilot
- Google Gemini
- Other AI-powered development tools

However:

- Understand the code generated by AI tools.
- Verify the correctness of generated implementations.
- Test all AI-assisted changes.
- Do not submit unreviewed, bulk-generated code.
- Do not use AI to generate meaningless or duplicate contributions.
- Be prepared to explain your implementation during code review.

**AI tools should support learning and development, not replace understanding and responsibility.**

---

## 11. Code Quality and Testing

Before submitting a pull request, verify:

- The application starts successfully.
- Existing functionality continues to work.
- New features behave as expected.
- API requests and responses are handled correctly.
- Database operations are validated.
- User permissions are enforced.
- Responsive layouts work correctly.
- No unnecessary dependencies or files are introduced.
- No sensitive credentials are exposed.

Add or update tests whenever appropriate.

---

## 12. Feature Development Guidelines

EduTalentX is an evolving platform. New features should extend the existing ecosystem without disrupting its current functionality.

Please follow these principles:

1. **Preserve existing features:** Do not remove existing working functionality to implement a new feature.
2. **Maintain backward compatibility:** Avoid breaking existing APIs, routes, database records or workflows.
3. **Modular development:** Implement new functionality in clearly separated and reusable modules.
4. **Follow the existing architecture:** Reuse established authentication, authorization and notification systems where appropriate.
5. **Avoid unnecessary changes:** Do not modify unrelated files or modules.
6. **Maintain consistency:** Follow the existing UI, design system and coding conventions.
7. **Test integration:** Verify that new modules work with existing features.
8. **Document changes:** Explain new configuration, dependencies and workflows.

Any breaking change or major architectural modification must be discussed with the maintainers before implementation.

---

## 13. Security Guidelines

Security is important for EduTalentX because the platform handles user profiles, applications, institution information and recruiter data.

- Never commit API keys, passwords, tokens or private credentials.
- Do not expose private user information.
- Validate and sanitize user input.
- Enforce role-based access control on the backend.
- Protect sensitive API endpoints.
- Follow secure authentication and session-management practices.
- Report security vulnerabilities privately to the project maintainers instead of publishing exploit details in public issues.

---

## 14. Code of Conduct

We expect every contributor to maintain a respectful and collaborative environment.

Please:

- Be respectful towards maintainers, mentors and contributors.
- Communicate professionally.
- Welcome beginners and support knowledge sharing.
- Accept constructive criticism.
- Avoid harassment, discrimination and inappropriate behaviour.
- Respect other contributors' work and ideas.
- Follow the official SWoC community guidelines.

Unacceptable behaviour may result in moderation or removal from the project according to applicable programme and repository policies.

---

## 15. Getting Help

If you face any issues while contributing:

1. Check the README and existing documentation.
2. Search existing GitHub issues and discussions.
3. Comment on the relevant issue with a clear explanation.
4. Include relevant error messages and steps to reproduce the problem.
5. Contact the project maintainers through the official repository communication channels.

Please be patient while waiting for reviews and responses.

---

## Thank You for Contributing! 💙

Every meaningful contribution helps make EduTalentX better.

Whether you are improving the user experience, fixing bugs, adding new features, enhancing performance or improving documentation, your efforts are appreciated.

Let's build a better education and career ecosystem together.

**Happy Coding! 🚀**

**Team EduTalentX**
