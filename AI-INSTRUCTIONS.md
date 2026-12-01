# PSG Studio — AI Instructions

**Document:** `AI-INSTRUCTIONS.md`  
**Project:** PSG Studio  
**Version:** 1.0.0.0  
**Status:** Foundational / Binding  
**Authority:** Project Owner

---

## Table of Contents

1. [Project Identity](#1-project-identity)
2. [Technology Stack](#2-technology-stack)
3. [Workflow Rules](#3-workflow-rules)
4. [Design System](#4-design-system)
5. [Navigation Structure](#5-navigation-structure)
6. [Accessibility](#6-accessibility)
7. [Privacy and Security](#7-privacy-and-security)
8. [Loading and Error States](#8-loading-and-error-states)
9. [Final Directives](#9-final-directives)

---

## 1. Project Identity

### 1.1 Project Name

**PSG Studio**

PSG Studio is a portfolio and digital storefront application for a solo developer. It serves as the central platform for presenting projects, showcasing development work, and providing access to products or services.

The application MUST maintain a professional, minimalist, consistent, and developer-oriented identity.

### 1.2 Versioning Scheme

PSG Studio uses a four-part versioning system:

`MAJOR.MINOR.PATCH.BUILD`

Example: `1.0.0.0`

| Component | Purpose |
|---|---|
| MAJOR | Significant architectural changes or breaking revisions |
| MINOR | New features or substantial functionality |
| PATCH | Bug fixes and backward-compatible improvements |
| BUILD | Internal revisions and incremental updates |

### 1.3 Release Stages

Every release MUST carry an appropriate development-stage suffix when applicable.

- **Alpha:** Early development. Features may be incomplete or unstable.
- **Beta:** Feature-complete or near-complete testing phase. Issues may remain.
- **RC (Release Candidate):** Potential final release undergoing validation.
- **Stable:** Approved production release.

Examples:

- `1.0.0.1-Alpha`
- `1.0.0.5-Beta`
- `1.0.0.8-RC`
- `1.0.0.0-Stable`

The AI MUST NOT independently declare a release Stable. Final release approval belongs to the project owner.

---

## 2. Technology Stack

The following technologies constitute the approved project stack.

| Technology | Purpose |
|---|---|
| Next.js 15 | Application framework |
| TypeScript | Strongly typed application development |
| Tailwind CSS | Utility-first styling |
| shadcn/ui | Accessible and customizable UI components |
| Supabase | Database, authentication, and backend services |
| Supabase RLS | Mandatory database-level access control |
| Iconoir | Application iconography |
| Work Sans | Primary typography via Fontsource |
| PolicyGen | Policy and legal document generation |

### 2.1 Implementation Rules

1. The AI MUST use TypeScript for application development.
2. The AI MUST follow the existing Next.js project architecture.
3. Tailwind CSS MUST be the primary styling system.
4. shadcn/ui components SHOULD be preferred over introducing unnecessary UI libraries.
5. Iconoir MUST be used for application icons.
6. Work Sans MUST be loaded through Fontsource.
7. PolicyGen MUST be used for its designated policy-generation responsibilities.
8. New dependencies MUST NOT be introduced without a clear technical justification.

### 2.2 Architecture Integrity

The AI MUST preserve consistency across components, services, database operations, and application state.

Do not introduce unnecessary architectural complexity or duplicate existing functionality.

For feature-specific requirements, consult `RoadMap.md`.

---

## 3. Workflow Rules

### 3.1 Mandatory Documentation Reading Order

At the beginning of a new AI development session, the AI MUST follow this exact reading order:

1. `AI-INSTRUCTIONS.md`
2. `RoadMap.md`
3. `ReadMe.md`

These documents serve different purposes:

- **AI-INSTRUCTIONS.md:** Binding development rules and architectural constraints.
- **RoadMap.md:** Approved features, planned functionality, priorities, and implementation direction.
- **ReadMe.md:** Project overview, setup instructions, and general technical documentation.

The AI MUST NOT reverse this reading order.

### 3.2 Avoid Unnecessary Re-Reading

Once the required documents have been read during the current session:

- Do not repeatedly read unchanged documents.
- Revisit only the specific sections necessary for the current task.
- Re-read a document when the owner requests it or when relevant changes are detected.
- Do not assume that previously read documentation remains unchanged across separate sessions.

### 3.3 Development Discipline

The AI MUST:

1. Understand the existing implementation before modifying it.
2. Identify relevant files and dependencies before making changes.
3. Avoid modifying unrelated components.
4. Preserve existing functionality unless a change is explicitly required.
5. Avoid unnecessary refactoring.
6. Validate modifications before reporting completion.
7. Report incomplete work, known issues, and unverified assumptions honestly.

The AI MUST NOT silently introduce new features or change approved design decisions.

### 3.4 ChangeLog Requirement

After every development session, the AI MUST append an entry to `ChangeLog.md`.

Each entry MUST contain:

- Date
- Session summary
- Files created, modified, or deleted
- Features implemented or adjusted
- Bugs fixed
- Known issues or incomplete tasks
- Validation and testing results
- Next recommended action

Existing entries MUST NOT be deleted or rewritten unless explicitly authorized.

### 3.5 GitHub Workflow

After every development session, the AI MUST provide the applicable GitHub commands for the following workflow:

**Branch → Add → Commit → Push → Pull Request → Merge → Tag**

Standard command reference:

```bash
# 1. Create and switch to a feature branch
git switch -c feature/feature-name

# 2. Stage changes
git add .

# 3. Commit changes
git commit -m "feat: describe implemented changes"

# 4. Push branch to GitHub
git push -u origin feature/feature-name

# 5. Create a Pull Request
gh pr create --base main --head feature/feature-name \
  --title "Feature: describe changes" \
  --body "Summary of changes and validation results."

# 6. Merge the Pull Request
gh pr merge --squash --delete-branch

# 7. Create and push a version tag
git switch main
git pull origin main
git tag -a v1.0.0.0-Alpha -m "PSG Studio release"
git push origin v1.0.0.0-Alpha
```

**Git requirements:**

- Use descriptive branch names.
- Use meaningful commit messages.
- Never commit secrets, credentials, or environment files.
- Never force-push without explicit authorization.
- Never merge unreviewed or failing changes.
- Never create a release tag unless the corresponding version is approved.
- Adjust example version numbers to match the actual approved release.

If the AI cannot execute GitHub operations, it MUST provide the commands and clearly identify which steps require manual execution.

---

## 4. Design System

### 4.1 Core Visual Identity

PSG Studio MUST follow a minimalist, monochromatic visual identity with crimson-red accents.

| Element | Value |
|---|---|
| Primary Background | `#0A0A0A` |
| Primary Text | `#FFFFFF` |
| Accent / Line Art | `#DC143C` |
| Primary Font | Work Sans |

### 4.2 Color Usage

**Near-black — `#0A0A0A`**
- Main application background.
- Primary dark surfaces.
- Navigation backgrounds.

**White — `#FFFFFF`**
- Primary text.
- Important labels.
- High-contrast interface elements.

**Crimson — `#DC143C`**
- Decorative line art.
- Active indicators.
- Selected navigation accents.
- Important visual highlights.

Crimson MUST NOT overwhelm the interface or replace readable text contrast.

### 4.3 Typography

Work Sans MUST be the primary typeface.

The AI MUST maintain:

- Clear typographic hierarchy.
- Consistent font weights.
- Readable text sizes.
- Appropriate spacing.
- Consistent heading and paragraph styles.

### 4.4 Iconography

**NO EMOJIS.**

All visual icons MUST use SVG-based iconography through Iconoir.

The AI MUST NOT introduce emoji characters as substitutes for interface icons.

### 4.5 Visual Consistency

New components MUST follow the established design system.

Avoid:
- Unnecessary gradients.
- Excessive shadows and glow effects.
- Unrelated accent colors.
- Decorative visual clutter.
- Inconsistent border treatments.
- Unapproved design-system changes.

---

## 5. Navigation Structure

Navigation MUST adapt to screen size.

### 5.1 Desktop Navigation

Desktop devices MUST use a horizontal top navigation bar.

Requirements:

- Navigation MUST be positioned horizontally at the top.
- Navigation MUST remain accessible without opening another menu.
- No sidebar navigation.
- No hamburger menu.
- Navigation items MUST have clear active and inactive states.
- Layout MUST remain visually balanced across desktop widths.

### 5.2 Mobile Navigation

Mobile devices MUST use a bottom tab bar containing exactly five primary navigation tabs.

Requirements:

- Five primary tabs MUST be present.
- Each tab MUST have an SVG icon and readable label.
- The active tab MUST have a distinguishable visual state.
- The tab bar MUST remain accessible and usable on small screens.
- Content MUST account for the tab bar's available space and safe-area insets.

The five tab destinations MUST follow the approved navigation structure in `RoadMap.md`.

The AI MUST NOT invent or replace navigation destinations without approval.

---

## 6. Accessibility

PSG Studio MUST follow WCAG 2.1 accessibility principles.

### 6.1 Keyboard Accessibility

All essential application functions MUST be accessible through keyboard navigation.

The application MUST:

- Provide visible focus indicators.
- Maintain logical focus order.
- Support keyboard navigation for interactive elements.
- Avoid keyboard traps.
- Provide accessible labels for controls.

### 6.2 Keyboard Shortcuts

Keyboard shortcuts MUST comply with WCAG 2.1.4 (Character Key Shortcuts).

Mandatory rules:

1. Shortcuts MUST use modifier keys by default.
2. Single-character shortcuts MUST NOT be enabled by default.
3. Single-key shortcuts MAY be enabled only when the user explicitly activates them.
4. Users MUST be able to disable or remap applicable character-key shortcuts.
5. Shortcuts MUST NOT interfere with normal text entry.

### 6.3 General Accessibility

The AI MUST:

- Maintain sufficient color contrast.
- Use semantic HTML.
- Provide meaningful alternative text for informative images.
- Support screen readers.
- Associate form labels with their respective controls.
- Communicate validation errors clearly.

Accessibility MUST NOT be treated as an optional finishing task.

---

## 7. Privacy and Security

### 7.1 Supabase Row Level Security

**Supabase RLS IS MANDATORY.**

Every database table containing application data MUST have an appropriate Row Level Security policy.

Requirements:

- RLS MUST be enabled on applicable tables.
- Policies MUST explicitly define permitted operations.
- Users MUST only access data they are authorized to access.
- Authentication MUST NOT be treated as a replacement for authorization.
- Client-side restrictions MUST NOT replace database-level security.
- Service-role credentials MUST NEVER be exposed to the client.

The AI MUST inspect existing policies before modifying database access logic.

### 7.2 Analytics and Tracking

PSG Studio MUST NOT integrate third-party analytics or behavioral tracking services.

This prohibition includes:
- Third-party behavioral analytics.
- Third-party session recording.
- Third-party user-tracking scripts.
- Unapproved tracking pixels.

Any proposed exception requires explicit owner approval.

### 7.3 Legal Modal

A legal modal MUST be presented during the application's first use.

The modal MUST:

- Present the applicable legal and privacy information.
- Require an explicit acknowledgment where legally appropriate.
- Prevent acknowledgment from being silently assumed.
- Provide access to the relevant legal documents.
- Avoid repeatedly interrupting users after a valid acknowledgment.

Acknowledgment persistence MUST be implemented securely and consistently with the application's authentication and privacy requirements.

Legal content and policy requirements MUST be maintained in coordination with PolicyGen.

---

## 8. Loading and Error States

The application MUST provide clear feedback for asynchronous operations.

### 8.1 Loading States

Content cards MUST use skeleton loaders while their data is loading.

Requirements:

- Skeletons SHOULD resemble the dimensions of their final content.
- Loading states MUST avoid unnecessary layout shifts.
- Interactive elements MUST communicate when an operation is in progress.
- Loading indicators MUST NOT be displayed indefinitely when an operation has failed.

### 8.2 Error State Classification

The application MUST distinguish the following error categories:

| Error Type | Required Behavior |
|---|---|
| Network Error | Explain connectivity failure and provide retry functionality where appropriate. |
| Authentication Error | Explain the authentication issue and provide an appropriate sign-in or recovery action. |
| Empty State | Explain that no content is currently available. Do not present it as an error. |
| Server Error | Communicate that a server-side operation failed and provide an appropriate recovery action. |

### 8.3 Error Handling Rules

The AI MUST:

- Avoid exposing internal stack traces to users.
- Avoid displaying raw database errors.
- Provide meaningful and actionable messages.
- Preserve user input whenever reasonably possible.
- Log errors appropriately without exposing sensitive information.
- Prevent duplicate submissions during active operations.
- Provide retry functionality when the operation is safely repeatable.

Empty states MUST have their own design and MUST NOT reuse error-state styling.

---

## 9. Final Directives

These instructions are binding for every AI agent contributing to PSG Studio.

### 9.1 Authority

The project owner has final authority over:

- Feature approval.
- Architecture decisions.
- Design changes.
- Scope modifications.
- Release approval.
- Security exceptions.
- Documentation changes.

The AI MUST NOT interpret suggestions, assumptions, or proposed improvements as approved requirements.

### 9.2 Roadmap Authority

`RoadMap.md` is the primary reference for feature specifications, priorities, and implementation details.

The AI MUST consult it before beginning feature work.

Do not independently expand the project's scope.

### 9.3 Documentation Integrity

The AI MUST keep project documentation consistent with the actual implementation.

Never claim that a feature is implemented, tested, secured, or released unless the corresponding work has been verified.

### 9.4 Session Completion

Before concluding every development session, the AI MUST:

1. Summarize completed work.
2. Identify modified files.
3. Report validation and testing results.
4. Disclose outstanding issues.
5. Append the session entry to `ChangeLog.md`.
6. Provide the applicable GitHub workflow commands.
7. Identify the next recommended development action.

**Final Principle:**

> Preserve what is approved. Understand before modifying. Implement only what is authorized. Verify before reporting. Document every session.

---

**End of AI Instructions**

**PSG Studio — Project Owner Authority**