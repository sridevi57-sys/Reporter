# Reporter

*Create professional academic reports without manually formatting every page.*

Reporter is a web-based academic report builder designed for college students preparing project, internship and seminar reports. It combines structured academic information, customizable cover templates, rich-text editing and server-side PDF generation in a unified workflow.

## Overview

Academic reports require consistent typography, institutional details, preliminary pages, chapter numbering, tables of contents and page layouts. Conventional word processors offer flexibility but require students to manage these details manually. Reporter separates content creation from document rendering, allowing students to concentrate on their report while retaining control over formatting.

## Features

| Feature | Description |
|---|---|
| Report types | Academic project, internship and seminar reports |
| Cover templates | Six structured designs with editable sections |
| Academic details | College, department, degree, students, roll numbers, faculty and internship information |
| Cover customization | Section ordering, visibility, typography, spacing and logo placement |
| Team layouts | Vertical, table and dotted student arrangements |
| Preliminary pages | Editable certificates, declarations, acknowledgements, abstracts and contents |
| Chapter management | Empty initial chapter list, add, edit, reorder, include or delete chapters |
| Rich-text editing | Headings, bold, italic, underline, lists, tables and page breaks |
| Table editing | Row and column operations, cell merging and splitting |
| Formatting | Fonts, margins, line spacing, page numbering, borders, headers and footers |
| Automatic contents | Page-aware table of contents with configurable presentation |
| PDF preview | Page navigation, page jump, zoom and fit-to-page |
| Flexible downloads | Full report, current page, selected sections or custom page range |
| Draft persistence | Local browser storage using IndexedDB |

## Report types and templates

| Report type | Available design configurations |
|---|---|
| Academic project | Classic Academic, University Bordered, Minimal Academic |
| Internship | Industry Internship, University Internship, Minimal Academic |
| Seminar | Technical Seminar, Minimal Academic |

Each report type supplies relevant academic fields and preliminary-page defaults. New reports begin without predefined chapters. Template configurations share a common rendering engine instead of maintaining separate PDF generators.

## Technology stack

| Layer | Technology | Responsibility |
|---|---|---|
| Application | Next.js App Router | UI and server API |
| Language | TypeScript | Typed report models and application logic |
| Interface | React, CSS | Interactive report builder |
| Editor | TipTap | Structured rich-text documents |
| Validation | Zod | Request and report schema validation |
| PDF generation | pdfmake / PDFKit | Document layout and PDF rendering |
| PDF manipulation | pdf-lib | Extracting selected pages |
| PDF preview | PDF.js | Rendering PDF pages in the browser |
| Persistence | IndexedDB | Local draft storage |
| Deployment target | Vercel, Node.js 22 | Web application and PDF API runtime |

## System architecture

Reporter follows a modular monolith architecture. The browser handles editing and draft persistence, while the server validates report data and generates PDFs. No separate database server or AI service is required for the core workflow.

mermaid
flowchart TB
    U[Student] --> UI[Next.js Report Builder]
    subgraph Browser
        UI --> D[Academic Details]
        UI --> T[Template and Cover Editor]
        UI --> C[Chapter and Rich Text Editor]
        UI --> F[Formatting Controls]
        D --> S[Report Configuration]
        T --> S
        C --> S
        F --> S
        S <--> I[(IndexedDB Draft)]
        P[PDF.js Preview] --> X[pdf-lib Page Extraction]
        X --> DL[PDF Download]
    end
    S -->|JSON POST| API[PDF Generation API]
    subgraph Server
        API --> V[Zod Validation]
        V --> R[Document Renderer]
        R --> L[Cover and Rich Text Layout]
        L --> M[pdfmake and PDFKit]
        M --> B[PDF Bytes and Section Metadata]
    end
    B -->|PDF Response| P


### Architectural responsibilities

- *Presentation layer:* collects academic information and provides report editing controls.
- *Domain layer:* represents report types, templates, academic fields, chapters and formatting as typed configuration objects.
- *Persistence layer:* saves and restores drafts locally without requiring an account.
- *Validation layer:* rejects invalid input, excessive payloads and incomplete required information.
- *Rendering layer:* converts structured content into PDF layout instructions and calculates page positions.
- *Export layer:* previews generated PDFs and extracts selected pages without rebuilding the document unnecessarily.

## User workflow

mermaid
flowchart TD
    A[Open Reporter] --> B{Existing draft?}
    B -->|Yes| C[Restore draft]
    B -->|No| D[Select report type]
    D --> E[Enter academic details]
    C --> F[Report builder]
    E --> F
    F --> G[Choose and customize templates]
    G --> H[Add and edit chapters]
    H --> I[Customize formatting]
    I --> J[Generate PDF]
    J --> K{Valid report and layout?}
    K -->|No| L[Show corrective message]
    L --> F
    K -->|Yes| M[Preview PDF]
    M --> N{Satisfied?}
    N -->|No| F
    N -->|Yes| O[Choose download scope]
    O --> P[Download PDF]


The builder allows users to revisit editing steps. Draft persistence is independent of PDF generation, so users can continue editing without generating a PDF after every change.

## Cover page architecture

Cover templates are structured collections of ordered sections rather than fixed images or hardcoded paragraphs. Each section contains editable text elements or logo configuration. Academic fields supply default values, while cover-specific overrides allow independent customization.

mermaid
flowchart LR
    A[Academic Details] --> C[Cover Configuration]
    B[Selected Template] --> C
    D[User Overrides] --> C
    C --> E[Ordered Visible Sections]
    E --> F[Resolve Text and Typography]
    F --> G[Measure Wrapped Content]
    G --> H[Allocate Flexible Spacing]
    H --> I{Fits One A4 Page?}
    I -->|Yes| J[Render Cover]
    I -->|No| K[Return Layout Error]


Typical sections include institutional information, logo, department, report title, submission statement, degree, student details, faculty information, organization details and academic year. Users can change section order and visibility without altering the underlying academic data.

### Layout principles

- A4 cover pages are constrained to one page.
- Text wrapping, logo dimensions, margins and borders contribute to measured layout height.
- Flexible spacing is adjusted before rejecting an oversized cover.
- Explicit typography overrides take precedence over defaults.
- Overfull content produces an actionable error rather than silently spilling onto another page.
- Template thumbnails represent generated cover designs rather than an independent HTML rendering engine.

## PDF generation pipeline

mermaid
sequenceDiagram
    actor Student
    participant Builder
    participant API as PDF API
    participant Validator as Validation
    participant Renderer
    participant Engine as pdfmake
    Student->>Builder: Generate PDF
    Builder->>API: POST /api/pdf/generate
    API->>Validator: Validate report configuration
    alt Invalid input
        Validator-->>API: Validation error
        API-->>Builder: Corrective response
    else Valid input
        Validator-->>API: Typed report
        API->>Renderer: Generate document
        Renderer->>Engine: Initial layout and measurement
        Engine-->>Renderer: Layout positions
        Renderer->>Renderer: Resolve contents and cover spacing
        Renderer->>Engine: Final document definition
        Engine-->>Renderer: PDF bytes
        Renderer-->>API: PDF and section metadata
        API-->>Builder: application/pdf response
        Builder-->>Student: PDF preview and download
    end


Rich-text content is converted into PDF-compatible structures, preserving supported headings, marks, alignment, lists and tables. The renderer resolves academic placeholders, constructs preliminary pages and chapters, calculates page-aware contents and applies document formatting. The final PDF is the source for both preview and download.

## Conceptual data model

mermaid
classDiagram
    class ReportConfig {
        reportKind
        academic
        pages
        chapters
        formatting
        numbering
    }
    class AcademicDetails {
        collegeName
        department
        projectTitle
        students
    }
    class StudentMember {
        id
        name
        rollNumber
    }
    class ReportPage {
        id
        title
        type
        enabled
        coverTemplate
        coverSections
    }
    class CoverSection {
        id
        label
        enabled
        teamLayout
        elements
    }
    class CoverElement {
        id
        label
        field
        text
        style
    }
    class ChapterItem {
        id
        title
        enabled
        content
    }
    ReportConfig *-- AcademicDetails
    AcademicDetails *-- StudentMember
    ReportConfig *-- ReportPage
    ReportConfig *-- ChapterItem
    ReportPage *-- CoverSection
    CoverSection *-- CoverElement


This diagram describes the principal relationships rather than every field in the TypeScript schema. Rich-text content is stored as structured editor documents, and student identifiers allow cover-specific formatting to survive changes to the team list.

## PDF API

| Property | Description |
|---|---|
| Endpoint | POST /api/pdf/generate |
| Input | JSON report configuration or standalone generation request |
| Success | Binary PDF response |
| Content type | application/pdf |
| Metadata | X-Page-Count, X-Report-Sections |
| Cache policy | no-store |

| Status | Meaning |
|---|---|
| 200 | PDF generated |
| 400 | Invalid report or missing required information |
| 413 | Request exceeds application payload limit |
| 422 | Page limit or cover layout constraint violated |
| 500 | Unexpected generation failure |
| 503 | Renderer busy |

The endpoint supports standalone generation with section-specific validation. The renderer also supplies section-to-page metadata for flexible downloads.

## Preview and download architecture

mermaid
flowchart TD
    A[Generated PDF Bytes] --> B[PDF.js Preview]
    A --> C{Download scope}
    C -->|Full report| D[Original PDF]
    C -->|Current page| E[pdf-lib Extraction]
    C -->|Selected sections| F[Resolve Section Page Ranges]
    C -->|Custom range| G[Validate Page Range]
    F --> E
    G --> E
    E --> H[Subset PDF]
    D --> I[Download]
    H --> I


Extracting pages from the generated document preserves their original formatting and numbering. Standalone generation is available when only specific report sections are needed.

## Draft persistence and privacy

Drafts are stored in IndexedDB within the browser. This reduces infrastructure requirements and allows editing without authentication. Report data is transmitted to the server when PDF generation is requested. Local persistence is not cloud synchronization or a backup: clearing browser storage, switching browsers or changing devices may make drafts unavailable.

## Project organization

| Path | Responsibility |
|---|---|
| app/builder/ | Academic details, cover editor, chapters, formatting and preview UI |
| app/api/pdf/generate/route.ts | PDF generation endpoint |
| lib/pdf/ | Cover layout, rich-text conversion, document rendering and PDF utilities |
| lib/validation/ | Report schemas and standalone validation |
| presets/ | Report types, template configurations and cover draft handling |
| types/report.ts | Shared report domain types |
| fonts/ | PDF font assets |
| public/ | Static assets and template thumbnails |
| next.config.ts | Next.js configuration and font file tracing |

## Reliability and deployment considerations

The application validates report data before rendering, limits concurrent renders per server instance, enforces payload and page constraints, and rejects invalid cover layouts. These controls reduce resource consumption but do not constitute distributed rate limiting or comprehensive abuse protection.

The deployment configuration targets Node.js 22 and bundles pdfmake rather than forcing it to load externally, addressing the PDFKit/fontkit module compatibility issue encountered in Vercel. Font assets are explicitly included in the serverless file trace. Successful production PDF generation must still be verified on the deployed environment.

Serverless request and response limits can affect large or image-heavy reports. Browser-local drafts are not synchronized across devices. Institutional formatting requirements vary, and users should verify the final document against their college guidelines.

## Future enhancements

- Fully bordered student tables with configurable headings and borders.
- Independent guide and reviewer placement, including side-by-side faculty layouts.
- Consistent default cover typography across templates.
- Static fit-to-page preview and simplified download controls.
- Improved PDF error diagnostics and deployment payload handling.
- Optional draft import/export and backup.
- Additional institution-specific templates and accessibility improvements.

## Project status

Reporter is an academic document generation application under active development. The core builder, structured cover system, rich-text editing, chapter management and PDF export pipeline are implemented. The latest proposed cover refinements and production deployment behavior should be verified before being treated as completed features.

---

*Reporter — Focus on your content, not repetitive document formatting.*
