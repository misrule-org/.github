# Accessibility

> [!IMPORTANT]
> This is a living document and will change and evolve as we learn from our mistakes and gain valuable knowledge from our community and users.

> [!WARNING]
> This document is on version 0.1 and intentionally vague in some areas until we have the correct information and tools to implement things like CI/CD testing and evaluation.

MISRULE is dedicated to all forms of social justice, especially accessibility and equity. This document covers the organizational commitments to access and how to broadly ensure the needs are met. Individual repositories may modify or have their own version of this document but must at least include this one. We treat accessibility as a first class goal along with security, privacy, performance, and maintainability. We promote active and intentional inclusion of users with disabilities or barriers to access throughout research, design, development, testing, release, and support.

## Priorities

We prioritize in all products where applicable:

* Accessibility Target: We work towards [WCAG 2.2 Level AA](https://www.w3.org/TR/WCAG22/). This target guides our work but is not a claim of verified conformance.
* Keyboard support: Every interactive element must be reachable and operable with a keyboard alone, with a visible focus indicator and logical tab order.
* Screen Reader Support: Content should render semantic HTML and logical heading hierarchy so it can be navigated with screen reader tools.
* Readable Content: We use plain language when possible (even in code), descriptive link text, sufficient color contrast, semantic lists, and meaningful alternative text.
* Translations: We will implement `i18n` support for all text with indicated language so assistive tech can pronounce them correctly.

## Reporting Accessibility Issues

If you run into an accessibility barrier, please let us know – We treat accessibility reports as expertise, not complaints.

1. Open an issue using the `accessibility issue template`.
2. Include, when possible:
    * What you were trying to do and what went wrong.
    * The page URL, component, screen as applicable.
    * Steps to reproduce.
    * Your operating system, browser if applicable, and any assistive technology (with versions).
    * A screen recording or screenshot, if you're comfortable sharing one.
    * Severity, using the [defined taxonomy].

### Severity

- Critical: prevents you from completing a core task.
- Serious: significant difficulty, but a workaround exists.
- Moderate: annoyance or inconsistent experience.
- Minor: minimal impact on usability.

### How We Respond

- We will acknowledge the report's experience promptly, respectfully, and constructively treating accessibility reports as valuable project expertise rather than compliance.
- We will not require reporters to disclose a diagnosis or other personal information.
- We will explain next steps, known limitations, and relevant dependencies.
- Where possible, we will provide a workaround while a fix is in progress.
- We will provide updates when the status or timeline changes.
- We may ask the reporter to confirm that a fix resolves the barrier before closing the issue.
- We will thank the reporter for helping improve the project.

## Scopes and Conformance

Each project will have different requirements and scopes where accessibility is addressed and should describe them in their own version of this document where applicable. Additionally, the project should prominently display the status of accessibility tests on the most current release and any conformance ratings with evidence.

---
*No LLMs were used on this document*
v 0.1
