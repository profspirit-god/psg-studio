# PSG Studio

**A Developer's Portfolio. A Digital Studio. A Community Hub.**

| Project Information | Details                      |
| ------------------- | ---------------------------- |
| Project Name        | PSG Studio                   |
| Current Version     | 1.0.0.0                      |
| Release Status      | Alpha                        |
| Application Type    | Portfolio / Studio App Store |
| Framework           | Next.js 15                   |
| Language            | TypeScript                   |
| Backend             | Supabase                     |
| Hosting             | Free-tier hosting            |
| Primary Font        | Work Sans                    |

---

## 1. Project Overview

### 1.1 What is PSG Studio?

PSG Studio is a personal portfolio and digital studio storefront developed by a solo developer.

It serves as a centralized platform for discovering, exploring, and accessing games, applications, and modifications (mods) created by the developer.

Rather than functioning solely as a traditional portfolio website, PSG Studio is designed to become a community hub where users can discover the developer's creations and explore the broader ecosystem of applications and experiences.

The platform combines three primary purposes:

- **Portfolio:** Showcase the developer's games, applications, and creative projects.
- **Digital Storefront:** Provide a centralized discovery point for available games, apps, and mods.
- **Community Hub:** Give users a unified environment for exploring the developer's other creations and managing their personal experience.

### 1.2 Project Vision

PSG Studio aims to establish a recognizable identity for the developer's independent projects.

Each application, game, or modification can exist as an independent product while remaining connected through the PSG Studio ecosystem.

The long-term vision is to create a unified digital environment where users can:

- Discover new projects.
- Explore available games and applications.
- Find modifications for supported projects.
- Track personal achievements.
- Customize their application experience.
- Access other products developed under the PSG Studio identity.

### 1.3 Target Audience

PSG Studio is intended for:

- Players interested in independently developed games.
- Users looking for practical applications.
- Communities interested in game modifications.
- Visitors exploring the developer's portfolio.
- Existing users who want a centralized place to access the developer's products.

---

## 2. Main Features and Navigation

PSG Studio uses five primary navigation tabs.

**Games · Apps · Search · Mods · You**

Each tab serves a distinct purpose.

### 2.1 Games

The Games section showcases games developed and published under the PSG Studio identity.

Primary purposes:

- Browse available games.
- Discover new releases.
- View game information and descriptions.
- Explore supported platforms and relevant game details.
- Access available game destinations.

This section acts as the primary game-discovery catalog.

### 2.2 Apps

The Apps section contains applications developed by the developer.

Primary purposes:

- Discover available applications.
- Browse application descriptions.
- Explore application features.
- View supported platforms.
- Access application destinations.

This section serves as the centralized catalog for the developer's software projects.

### 2.3 Search

Search provides a unified discovery experience across the PSG Studio ecosystem.

Users should be able to search for relevant content across:

- Games.
- Applications.
- Mods.

Search is intended to reduce navigation friction and make discovering specific projects easier.

### 2.4 Mods

The Mods section provides a centralized location for modifications and additional content created for supported games or applications.

Primary purposes:

- Discover available modifications.
- Identify the projects associated with each mod.
- View mod descriptions and relevant information.
- Access available mod destinations.

Mods are treated as part of the broader PSG Studio ecosystem rather than isolated content.

### 2.5 You

The You section is the user's personalized space within PSG Studio.

It provides access to personal information, achievements, settings, and appearance customization.

Its primary areas include:

**Achievements**

- Display earned achievements.
- Present user progress.
- Recognize user activity and milestones.

**Settings**

- Manage available account and application preferences.
- Access relevant configuration options.

**Appearance**

- Modify supported application appearance settings.
- Customize the visual experience.
- Provide personalization options without compromising the core design identity.

The You section is intended to make PSG Studio feel like a personalized application rather than a static product catalog.

---

## 3. Design Philosophy and Visual Identity

### 3.1 Design Direction

PSG Studio follows a minimalist conceptual design philosophy.

Its visual identity combines:

- Technical minimalism.
- Conceptual line art.
- Futuristic interfaces.
- Spaceship-inspired elements.
- Mechanical and machine-inspired motifs.

The design should communicate precision, technology, and independent creativity without becoming visually overwhelming.

### 3.2 Color Palette

The application uses three primary colors.

| Color       | Hex Code  | Purpose                              |
| ----------- | --------- | ------------------------------------ |
| Near-black  | `#0A0A0A` | Primary background and surfaces      |
| White       | `#FFFFFF` | Primary text and contrast            |
| Crimson Red | `#DC143C` | Accent color and conceptual line art |

Crimson red is primarily used for visual emphasis, active indicators, and line-art details.

The overall interface should remain predominantly near-black and white.

### 3.3 Typography

**Work Sans** is the primary typeface.

It is selected for its clean, modern, and readable appearance.

The font is integrated through Fontsource to maintain consistent typography across the application.

### 3.4 Iconography

The application uses SVG-based iconography through Iconoir.

Emojis are not part of the interface design system.

---

## 4. Technology Stack

PSG Studio uses a modern web development stack selected for maintainability, accessibility, performance, and privacy-conscious development.

| Technology   | Purpose              | Rationale                                       |
| ------------ | -------------------- | ----------------------------------------------- |
| Next.js 15   | Frontend framework   | Application routing, rendering, and performance |
| TypeScript   | Programming language | Type safety and maintainability                 |
| Tailwind CSS | Styling              | Consistent and maintainable styling             |
| shadcn/ui    | UI components        | Accessible and customizable components          |
| Supabase     | Backend services     | Database and authentication                     |
| Supabase RLS | Database security    | Database-level access control                   |
| Iconoir      | Icons                | Consistent SVG iconography                      |
| Fontsource   | Typography           | Self-hostable font assets                       |
| PolicyGen    | Policy generation    | Support for legal and policy documentation      |

### 4.1 Next.js 15

Next.js provides the foundation for the application.

It handles:

- Application routing.
- Page rendering.
- Component organization.
- Server-side functionality.
- Frontend application structure.

Its capabilities allow PSG Studio to operate as a unified application rather than a collection of disconnected pages.

### 4.2 TypeScript

TypeScript provides static typing and helps reduce implementation errors.

It improves:

- Code reliability.
- Component consistency.
- Data structure management.
- Maintainability.
- Development efficiency.

### 4.3 Tailwind CSS and shadcn/ui

Tailwind CSS provides the styling foundation.

shadcn/ui supplies customizable and accessible interface components.

Together, they allow the application to maintain a consistent design system without introducing unnecessary component-library dependencies.

### 4.4 Supabase and Row Level Security

Supabase provides backend functionality, including database and authentication services.

**Security is a core architectural consideration.**

Supabase Row Level Security (RLS) is mandatory for applicable database tables.

RLS ensures that database operations are restricted according to explicitly defined authorization policies.

The application MUST NOT rely exclusively on frontend restrictions to protect user data.

The public Supabase anonymous key is used for client-side access under the configured RLS policies. Privileged credentials must never be exposed to the browser.

### 4.5 Privacy and Security Focus

PSG Studio follows a privacy-conscious development approach.

Key principles:

- Supabase RLS is mandatory.
- No third-party analytics services.
- No unnecessary behavioral tracking.
- Sensitive credentials must remain server-side.
- Database permissions must be explicitly defined.
- Authentication and authorization must be treated as separate concerns.

The goal is to minimize unnecessary external dependencies while maintaining appropriate application security.

### 4.6 Hosting

PSG Studio is designed to operate using free-tier hosting services.

Hosting providers and service configurations may change as the project develops.

The application should avoid unnecessary infrastructure costs and remain compatible with its intended free-hosting deployment model.

---

## 5. Application Architecture

### 5.1 High-Level Architecture

PSG Studio follows a frontend-and-backend architecture.

The Next.js application handles the user interface, navigation, and application logic.

Supabase provides backend services, including authentication and database access.

Database access is protected through Supabase RLS policies.

### 5.2 Architecture Diagram

```text
                 PSG STUDIO
                      |
                      |
             Next.js 15 Application
                      |
             TypeScript / React
                      |
          +-----------+-----------+
          |           |           |
        Games        Apps       Search
          |           |           |
          +-----------+-----------+
                      |
              +-------+-------+
              |               |
             Mods             You
              |               |
              |       Achievements
              |       Settings
              |       Appearance
              |               |
              +-------+-------+
                      |
                Application
                   Logic
                      |
                Supabase Client
                      |
               Supabase Backend
                      |
             +--------+--------+
             |                 |
         Authentication     Database
                                 |
                            RLS Policies
                                 |
                         Authorized Access
```

### 5.3 Architecture Principles

The architecture should maintain the following separation:

**Presentation Layer**

- Navigation.
- Pages.
- UI components.
- Visual styling.
- Responsive layouts.

**Application Layer**

- Business logic.
- Search functionality.
- User preferences.
- Achievement handling.
- Application state.

**Backend Layer**

- Authentication.
- Database operations.
- Authorization policies.
- Persistent user data.

The AI MUST avoid unnecessary coupling between these layers.

---

## 6. Local Development Setup

### 6.1 Prerequisites

Install the following before starting development:

- Node.js (compatible with Next.js 15).
- npm.
- Git.
- A Supabase project.
- A code editor such as Visual Studio Code.

### 6.2 Clone the Repository

```bash
git clone https://github.com/profspirit-god/psg-studio.git

cd psg-studio
```

Replace the repository URL if the project's official repository changes.

### 6.3 Install Dependencies

```bash
npm install
```

### 6.4 Configure Environment Variables

Create a `.env.local` file in the project root.

Add the following variables:

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url

NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

Replace the placeholder values with the corresponding credentials from your Supabase project.

**Environment variable requirements:**

| Variable                        | Purpose                                   |
| ------------------------------- | ----------------------------------------- |
| `NEXT_PUBLIC_SUPABASE_URL`      | Supabase project URL                      |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Public Supabase anonymous/publishable key |

These are the only Supabase environment variables required for the documented local setup.

Important security considerations:

- The URL and anonymous key are public client configuration values.
- Database access MUST be protected by correctly configured RLS policies.
- Never place a Supabase service-role key in `.env.local` or any client-accessible environment variable.
- Never commit `.env.local` to GitHub.
- Ensure `.env.local` is included in `.gitignore`.

### 6.5 Start the Development Server

```bash
npm run dev
```

Open the application in your browser:

```text
http://localhost:3000
```

### 6.6 Production Build

To verify the production build:

```bash
npm run build
```

To run the production build locally:

```bash
npm run start
```

### 6.7 Development Command Reference

| Command         | Description                  |
| --------------- | ---------------------------- |
| `npm install`   | Install project dependencies |
| `npm run dev`   | Start development server     |
| `npm run build` | Generate production build    |
| `npm run start` | Start production server      |
| `npm run lint`  | Run linting, if configured   |

---

## 7. Environment and Configuration

### 7.1 Environment Files

The project uses environment variables for external service configuration.

Local development uses:

```text
.env.local
```

Production hosting MUST provide the corresponding environment variables through its secure environment configuration.

### 7.2 Supabase Configuration

The application requires:

1. A valid Supabase project URL.
2. A public anonymous/publishable key.
3. Properly configured database tables.
4. Appropriate RLS policies.
5. Authentication configuration where applicable.

Supabase configuration MUST be consistent between development and production environments.

### 7.3 Configuration Security

The AI and developers MUST:

- Never hardcode private credentials.
- Never expose service-role credentials.
- Never commit environment files containing credentials.
- Verify RLS policies before relying on client-side database access.
- Keep development and production configuration appropriately separated.

---

## 8. Responsive Application Experience

PSG Studio is intended to provide a consistent experience across desktop and mobile devices.

### Desktop

- Horizontal top navigation.
- No sidebar navigation.
- No hamburger navigation.
- Content-oriented layouts.
- Appropriate use of available screen space.

### Mobile

- Five-tab bottom navigation.
- Touch-friendly controls.
- Responsive content cards.
- Safe-area-aware layouts.
- Readable typography and spacing.

The interface MUST preserve the same core identity across screen sizes.

---

## 9. Documentation Structure

The project maintains separate documentation files to avoid mixing development instructions, project information, and feature planning.

| Document             | Responsibility                                        |
| -------------------- | ----------------------------------------------------- |
| `AI-INSTRUCTIONS.md` | Binding instructions for AI coding agents             |
| `ReadMe.md`          | Project overview, setup, technology, and architecture |
| `RoadMap.md`         | Approved features, priorities, and development plans  |
| `ChangeLog.md`       | Historical record of development sessions and changes |

Each document MUST retain its designated responsibility.

Feature specifications and future development plans belong in `RoadMap.md`, not this document.

Historical development records belong in `ChangeLog.md`.

---

## 10. Project Principles

PSG Studio is guided by the following principles:

1. **Privacy First:** Protect user information through proper authorization and database security.
2. **Minimalism:** Prioritize clarity and functionality over unnecessary decoration.
3. **Consistency:** Maintain a recognizable design and interaction language.
4. **Accessibility:** Make essential functionality accessible to different users and devices.
5. **Maintainability:** Prefer understandable, modular, and well-structured code.
6. **Independence:** Maintain a centralized identity for the developer's independently created products.
7. **User Personalization:** Give users meaningful control over their individual application experience.

---

## Project Identity

**PSG Studio**

_A centralized home for independently created games, applications, and modifications._

**Developer:** PSG Studio  
**Repository Owner:** `profspirit-god`

---

**End of ReadMe.md**
