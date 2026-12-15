# Wayfinder: Features and Technology Report

Working draft v0.1

## 1. Overview

Wayfinder is a mental health platform that brings three kinds of support into one place: a peer support chat, an AI companion, and bookable sessions with licensed therapists. People can start wherever feels right on a given day and move between kinds of support as their needs change.

The project is at concept stage. A static visual mockup of the landing page exists, but nothing is functional yet. This report sets out the intended features and the technology used so far, along with a proposed stack for a real build. The production technology choices are proposals for discussion, not final decisions.

## 2. Features

### 2.1 Peer support chat

- Themed chat rooms (for example, sleep and stress) with a live count of people online.
- Anonymous by default: people join under a nickname.
- One-to-one chats with trained peer supporters.
- Moderated rooms, with the ability to report a message or leave a room at any time.

### 2.2 AI companion (Wayfinder AI)

- A private conversation space, available at any hour.
- Supportive, reflective responses that help people untangle their thoughts.
- Clear limits: it does not diagnose and does not replace a therapist, and it says so.
- Crisis handoff: if a conversation points to a crisis, it shares emergency options and encourages the person to talk to a human.

### 2.3 Therapist booking

- Therapist profiles showing credentials, specialties, and available time slots.
- Booking of video sessions of 30 to 60 minutes.
- Rescheduling up to 24 hours before a session.
- Therapist licenses and credentials verified before they can accept bookings.

### 2.4 Safety and privacy

- Verified therapists and trained, moderated peer rooms.
- Encrypted chats and session details, with user control over deleting their data.
- A crisis support link shown on the page, with a clear statement that Wayfinder is not an emergency service.

### 2.5 General experience

- Account sign-up and login.
- Responsive layout for phones and desktops.
- Light and dark themes, visible keyboard focus, and reduced motion respected for accessibility.

## 3. Technology

### 3.1 What exists today: the landing page mockup

A single static file with no backend and no data.

- **HTML and CSS** for structure and styling, with CSS variables driving the color system and the light and dark themes.
- **Inline SVG** for the logo and the winding trail illustration in the hero.
- **Google Fonts**: Bricolage Grotesque for headings and Figtree for body text.
- **Responsive CSS** (grid and flexbox) that adapts the layout for mobile screens.
- **No JavaScript**: buttons, chat messages, therapist names, and time slots are placeholders.

### 3.2 Proposed production stack

- **Frontend:** React with TypeScript (for example, Next.js), web first, mobile app later.
- **Backend:** a TypeScript or Python API service for accounts, rooms, bookings, and permissions.
- **Database:** PostgreSQL for users, therapist profiles, availability, and bookings, with encryption at rest.
- **Real-time chat:** WebSockets (or a managed real-time service) with message storage, a reporting queue, and moderator tools.
- **AI companion:** a large language model accessed through an API, with a system prompt that sets boundaries, automated crisis detection, and a handoff to emergency resources.
- **Video sessions:** a managed WebRTC video provider.
- **Scheduling and payments:** an availability and calendar engine for therapists, plus a payments provider for paid sessions.
- **Security:** TLS in transit, role-based access control, multi-factor authentication for therapists and moderators, and audit logging.
- **Hosting and operations:** a major cloud provider, automated deployment pipelines, and monitoring with alerts.

## 4. Risks and open questions

- **Regulation and privacy:** health data is regulated differently depending on where the platform operates (for example, HIPAA or GDPR). Target regions need to be settled early because they shape the architecture.
- **Crisis handling:** a clear, tested process for what happens when someone is at risk, in peer rooms and in AI conversations, including who responds and how quickly.
- **AI safety:** extensive testing against sensitive scenarios before launch, plus ongoing review of conversations where users consent.
- **Peer supporter and moderator capacity:** training, supervision, and coverage across time zones.
- **Therapist verification:** the process for checking licenses, and how often it is repeated.
- **Clinical oversight:** advice from qualified clinicians on wording, boundaries, and escalation rules.

## 5. Suggested next steps

- Decide the launch regions and review the privacy and health data rules that apply.
- Build an interactive prototype of the booking flow and test it with a few users.
- Prototype the AI companion with a safety review and a crisis handoff.
- Define training and moderation guidelines for peer supporters.
- Confirm the technology choices above and estimate effort and cost.
