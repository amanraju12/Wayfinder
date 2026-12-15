# Wayfinder

A concept for a mental health platform that brings three kinds of support into one place:

- **Peer support chat**: moderated, anonymous-by-default rooms and one-to-one chats with trained peer supporters.
- **Wayfinder AI**: a private AI companion with clear limits and a handoff to crisis resources.
- **Therapist booking**: browse verified, licensed therapists and book video sessions.

> **Status: concept / design mockup.** Nothing here is functional yet. The names, messages and therapists in the mockup are placeholders. Wayfinder is not an emergency service.

## What's in this repository

| Path | What it is |
| --- | --- |
| `index.html` | Static landing page mockup (HTML + CSS only, no build step) |
| `docs/REPORT.md` | Working report: planned features and technology |
| `CONTRIBUTING.md` | How to suggest changes |
| `SECURITY.md` | How to report security or safety concerns |
| `LICENSE` | MIT license |

## View the mockup

Open `index.html` in any browser, or publish it for free with GitHub Pages:

1. Go to **Settings → Pages** in your repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch `main` and folder `/ (root)`, then save.

Your page will appear at `https://<your-username>.github.io/<repo-name>/` after a minute or two.

## Technology

**Today (mockup):** plain HTML and CSS, inline SVG, Google Fonts (Bricolage Grotesque, Figtree), CSS variables for light and dark themes, no JavaScript.

**Proposed for a real build:** React + TypeScript frontend, a Node or Python API, PostgreSQL, WebSockets for chat, an LLM API for the AI companion, a managed WebRTC provider for video, and standard security practices (TLS, encryption at rest, role-based access, MFA for staff). See [`docs/REPORT.md`](docs/REPORT.md) for details.

## Roadmap

- [ ] Decide launch regions and review applicable health data rules
- [ ] Interactive prototype of the booking flow
- [ ] AI companion prototype with safety review and crisis handoff
- [ ] Peer supporter training and moderation guidelines

## If you need help right now

Wayfinder is a design project, not a support service. If you or someone else is in immediate danger, contact your local emergency number or a crisis line.

## License

[MIT](LICENSE)
