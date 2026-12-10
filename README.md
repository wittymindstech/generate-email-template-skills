# Bedrock Email Designer Skills

A GitHub-ready skill package for an Amazon Bedrock AgentCore Harness that generates premium HTML email templates.

## Contents

- `SKILL.md` — single root skill file with the master workflow and eight specialist workflows.
- `assets/design-guidelines.md` — visual system and layout guidance.
- `assets/email-client-compatibility.md` — practical client support and progressive enhancement notes.
- `assets/email-component-library.md` — reusable email module patterns and placeholder conventions.

## Harness setup

1. Push this directory to a GitHub repository.
2. Configure the AgentCore Harness skill source to point to the repository and the branch containing `SKILL.md`.
3. Ensure the source points to the repository root, where `SKILL.md` exists.
4. Attach the master system prompt from your harness configuration separately; the skill file provides task-specific operating procedures.
5. Test retrieval by asking the agent to generate a responsive promotional email and explain which specialist workflows it used.

## Important

The package contains instructions and code-generation guidance. It does not itself host images, create GIFs, send email, or test inbox rendering. Connect appropriate image/GIF generation, S3 or HTTPS asset hosting, email rendering tests, and an approved sending service if those actions are required.

## Placeholder convention

Use explicit placeholders such as `{{BRAND_NAME}}`, `{{HERO_IMAGE_URL}}`, `{{PRIMARY_CTA_URL}}`, and `{{UNSUBSCRIBE_URL}}` when values are unknown. Replace them before sending.
