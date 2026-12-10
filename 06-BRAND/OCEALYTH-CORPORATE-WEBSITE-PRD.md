# OCEALYTH Corporate Website — Product Requirements v1.0

**Project:** OCEALYTH public corporate website  
**Parent:** RdPayne6  
**Status:** Specification approved for implementation planning  
**Repository:** Must be a dedicated repository, separate from RdPayne6-AI-LAB, Command Center and all product repositories.

## 1. Purpose

Present OCEALYTH as a credible technology and software studio, explain its capabilities and divisions, showcase selected work, and provide a clear route for prospective clients and partners to make contact.

The site is public-facing. It is not the internal Command Center and must not expose internal tasks, private project notes, credentials, financial information or AI-agent operations.

## 2. Audience

- Businesses seeking web, mobile or custom software.
- Potential collaborators and developers.
- Product partners and prospective investors.
- Users discovering OCEALYTH products.

## 3. Information architecture

1. Home
2. Studio / About
3. Capabilities
4. Divisions
5. Selected Work / Portfolio
6. Contact
7. Privacy and legal pages when operationally required

## 4. Homepage structure

- Hero: OCEALYTH / Beyond Imagination / Technology & Software Studio.
- Short positioning statement with a clear contact action.
- Capabilities: software engineering, mobile/web applications, AI and automation.
- Division cards: Systems, Intelligence, Interactive, Sonic and Labs.
- Selected projects with accurate status labels (concept, prototype, beta, released).
- Studio principles and delivery approach.
- Contact call to action and footer.

## 5. Visual and interaction requirements

- Corporate cosmic identity: Cosmic Navy, Deep Space, Electric Blue, Stellar Silver and Starlight.
- Space imagery should be restrained and support legibility; avoid generic stock-heavy galaxy wallpaper.
- Responsive layout, designed mobile-first and tested on iPhone 14 dimensions and desktop.
- Accessible contrast, keyboard navigation, visible focus states, semantic headings and descriptive alt text.
- Motion must be subtle, optional/reduced-motion aware and never block content.
- Fast loading, optimized assets and no autoplay audio/video.
- Spanish and English-ready content architecture; initial launch language to be confirmed before copy freeze.
- SEO metadata, social preview image, favicon and app/site icons.

## 6. Technical approach

Choose a maintainable static-first architecture unless requirements justify a backend. Keep secrets out of client code. Use environment variables for deployment configuration. Contact form, analytics, cookie consent and CRM integrations require explicit privacy and security review before activation.

No paid services or subscriptions should be introduced without founder approval. The first prototype should be deployable using a free/low-cost hosting option.

## 7. Trust and legal content

Do not invent clients, testimonials, certifications, company registration details, office address or service guarantees. Use only verifiable projects and accurately describe their development status. Before commercial launch, confirm the legal entity/operator details, privacy notice, cookie requirements, terms and contact channel with appropriate professional guidance.

## 8. Initial implementation milestones

1. Brand assets and content tokens.
2. Responsive home page and reusable components.
3. Division and portfolio sections.
4. Contact route and legal placeholders (not published as final legal advice).
5. Accessibility, performance, responsive and cross-browser QA.
6. Founder review and approval.
7. Deploy only after domain, legal operator details and public copy are approved.

## 9. Acceptance criteria

- Works on iPhone 14 portrait and common desktop widths.
- Clear distinction between OCEALYTH corporate identity and retro-futurist Interactive division.
- No internal Command Center content or private project data.
- No fabricated testimonials, clients or claims.
- Lighthouse-style performance/accessibility review with issues documented.
- Founder approval before public deployment.
