# Selected engineering work

A concise technical portfolio for reviewers. The projects below demonstrate Android development, local AI, full-stack applications, secure data handling, and creative frontend engineering.

## Project highlights

| Project | Problem addressed | Engineering approach |
|---|---|---|
| [TalentForge](https://github.com/Dev-belani15/resume-builder) · [Live demo](https://talentforge.embarko.app/) | Make resume creation and review accessible | Next.js, TypeScript, browser-side document parsing, privacy-conscious masking, user-controlled AI suggestions and document export |
| [PRESY AI](https://github.com/Dev-belani15/presy-ai) | Make document and image assistance available without a cloud AI subscription | Local Ollama model, Python/FastAPI, document retrieval, ChromaDB and React; local conversation storage |
| [PRESY Offline Studio](https://github.com/Dev-belani15/presy-offline-studio) | Unify local audio and reading in an Android application | Kotlin, Jetpack Compose, Media3 playback, Room, DataStore and widgets |
| [ADG Billing](https://github.com/Dev-belani15/adg-billing-app) | Organize small-business checkout and stock workflows | Next.js, Prisma, typed invoice and inventory logic, barcode workflows, GST calculations |
| [BunBudget](https://github.com/Dev-belani15/BunBudget) | Keep budgeting simple without requiring a cloud account | Local-first mobile interface, Capacitor, date validation and storage safeguards |
| [DreamRoom Designer](https://github.com/Dev-belani15/dreamroom-designer) · [Live demo](https://dreamroom-designer.embarko.app/) | Let users experiment with furniture placement and room design | Next.js, TypeScript, Zustand state/history, SVG artwork, room editing and PNG export |
| [ROSSO](https://github.com/Dev-belani15/rosso-art-of-speed) · [Live demo](https://rosso-art-of-speed-nine.vercel.app/) | Turn automotive photography and film into an interactive editorial experience | HTML, CSS, JavaScript, coordinated scroll motion, selectable chapters and accessible controls |
| [Blog Password Manager](https://github.com/Dev-belani15/blog-password-manager) | Separate encrypted credential access from administration | TypeScript, React, Express, envelope encryption, role-based API workflows |
| [DomainPortal](https://github.com/Dev-belani15/domain-manager-app) | Organize domain submissions for multiple client accounts | Express, Supabase/PostgreSQL, Firebase integration and tenant-scoped data workflows |

## Reproducible engineering verification

The following is a **local verification snapshot from 30 December 2026**, using fresh checkouts and synthetic test data. It is not a continuous-integration badge, security certification, or a claim that every platform and external integration has been tested. Repository links point to current source; the abbreviated commit identifies the checked revision.

| Repository | Revision | Evidence |
|---|---|---|
| TalentForge | `26f48a8` | 18 unit tests passed; TypeScript and production build passed |
| BunBudget | `0b428be` | 10 tests passed, including date and persistence behavior |
| ADG Billing | `b9c5d90` | 12 unit tests passed; Prisma client generation and Next.js build passed |
| Blog Password Manager | `5fc3a41` | 4 cryptography tests and 4 API acceptance tests passed; typecheck and build passed |
| DomainPortal | `f77587a` | 40 automated checks passed with a disposable pre-seeded local test database; production frontend build passed |
| DreamRoom Designer | `e9a1762` | Next.js production build passed |
| PRESY AI | `6f78523` | Frontend build passed; five backend Python files passed syntax parsing |
| ROSSO | `8e65ab7` | JavaScript syntax check passed; live page responded |
| PRESY Offline Studio | `c3b63f1` | Source and build instructions inspected; Android SDK build not run in this environment |

All three listed live demo homepages returned HTTP 200 during verification. Availability is not a complete browser interaction or backend test.

### Run the checks yourself

Each repository's README documents installation and usage. Use the committed package lockfile where provided. Examples:

```bash
# In supported Node.js projects
npm ci
npm test
npm run build

# In TalentForge and Blog Password Manager
npm run typecheck
```

For TypeScript tests when a restricted local environment blocks the tsx command's IPC socket, use `node --import tsx --test` with the repository's test files. DomainPortal's checks assume a disposable test database with a synthetic administrator; never aim these tests at production data.

## Engineering principles

- Clear separation between interface, application logic and data.
- Environment-based secret configuration; keep personal data and runtime stores out of source control.
- Reproducible setup, independently checkable test results and responsible use of external APIs.
- Honest scope: distinguish implemented functionality from planned work, and prototypes from production services.

[Back to developer profile](README.md).