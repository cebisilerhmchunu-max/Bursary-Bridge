# Bursary-Bridge
Bursary matching and application platform for South African students and funders.
# Bursary-Bridge

A web platform that matches South African students to bursaries and helps funding organisations manage applications.

**Live site:** [www.bursarybridge.com](https://www.bursarybridge.com)

![Bursary-Bridge home page](docs/images/home.png)

## The problem

Bursary information in South Africa is scattered across aggregator sites, funder pages, PDFs, and notice boards. Eligibility rules sit inside prose. Students read each page, judge their own eligibility, and re-enter the same details on every form. Funders receive applications as email attachments and screen them by hand.

## The solution

Bursary-Bridge holds funding opportunities as structured, machine-readable criteria. A student enters their details once. The system scores every opportunity against the student profile and explains each score. Funders publish criteria once and manage applicants in one place.

## Features

**For students**
- One profile with identity, academic, subject result, and household details. Reuse it across applications.
- Weighted matching with a per-criterion explanation. Each criterion shows as met, not met, or could not be evaluated.
- Rule-based eligibility result: eligible, not eligible, or pending verification.
- Searchable directory of all opportunities. Each listing shows its source and the date it was last checked.
- Application workflow with document uploads and status tracking.
- Assisted completion of PDF application forms. The system records a confidence level for each field and leaves low-confidence fields empty.
- Motivational letter composer. It uses facts from your profile and your own answers.
- In-app notifications.

**For organisations**
- Publish funding programmes with structured eligibility criteria.
- Receive, review, shortlist, and select applicants. Each step leaves an audit record.
- Bulk intake of applications received outside the system, with duplicate detection and a review step before import.

**For administrators**
- Manage the catalogue of institutions, qualifications, and subjects.
- Suspend and restore accounts.

**Ingestion**
- Imports opportunities from agreed public sources.
- Records the source of each listing.
- Rejects listings it cannot resolve instead of guessing.

## Tech stack

| Area | Technology |
|---|---|
| Language | TypeScript 5.7 |
| Framework | Next.js 15.5 (App Router), React 19 |
| Styling | Tailwind CSS 3.4 with design tokens |
| Database | PostgreSQL 16 |
| ORM | Prisma 6.19 |
| Validation | Zod 3.25, shared by server and browser |
| Documents | pdf-lib, pdfjs-dist, JSZip |
| Ingestion | Cheerio |
| Auth | bcryptjs, server-side sessions in an httpOnly cookie |
| Testing | Playwright, custom TypeScript test harnesses |
| Hosting | Vercel |

## Getting started

**Requirements**
- Node.js 20 or later
- PostgreSQL 16

**Setup**

```bash
git clone <repo-url>
cd <repo-folder>
npm install
cp .env.example .env
```

Add your database connection string to `.env`. Then run:

```bash
npx prisma migrate dev
npm run dev
```

Open `http://localhost:3000`.

## Testing

```bash
npm run test:pdf
```

This runs the PDF accuracy harness. It fills prepared application forms and reports how many fields the system populated correctly.

The project has 13 test harnesses covering unit, integration, end-to-end, and accuracy tests. Playwright runs the browser tests.

**Results:** [add pass counts and the PDF extraction accuracy figure here]

## Project structure

```
app/            Pages, layouts, and route handlers
components/     Interface components
prisma/         Schema and migrations
docs/           Project documents
```

Update this list to match your repository.

## Documentation

Project documents are in the [`docs`](docs) folder:
- Software Requirements Specification
- Design document
- Test Plan
- Final year project proposal

## Scope limits

- The system records selection decisions. It does not move money.
- It records submitted documents and flags items to check. It does not confirm documents with the issuing authority.

## Team

Final year project, Department of Computer Science, 2026. Responsibilities as planned in the project proposal:

| Member | Area |
|---|---|
| CPP Mchunu | Requirements, student-facing screens, sprint reviews |
| A Nsibande (team leader) | Data model, matching and eligibility, ingestion |
| KN Bikile | Organisation portal, bulk intake |
| SP Tshazi | Document processing, test suites, Test Plan |

## My contribution

- Built the front end with Next.js, React, and Tailwind CSS.
- Wrote the project documentation.

## Data and privacy

The platform handles student personal and household data. See the POPIA notice on the live site.

## Licence

[Add licence, or state that the project is for academic use.]
