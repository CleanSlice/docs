# Refactoring a Slice

A refactor changes **where code lives and how it is shaped, never what it does**. This page is the checklist to hand an agent (or yourself) when the request is "refactor the API": what the target layout is, which misplacements come up again and again, and how to prove the result is the same program in a better shape.

## Scope

| In scope | Separate task |
|---|---|
| Moving files to the canonical folder | Changing a Prisma model or migration |
| Renaming to the standard class/file name | Changing a route, `operationId`, DTO field or response |
| Splitting a God-gateway into gateway + repository + mapper | Adding or removing an endpoint |
| Moving a business rule from controller/gateway/mapper into the service | Changing what the rule does |
| `interface IXGateway` → `abstract class IXGateway` | Changing the gateway's method set |
| Deleting a `UserRepository` that only wraps Prisma | Switching `uuid()` ids to `formatId` (needs a migration plan) |

Anything from the right column that the audit uncovers is written down under **Found, not done** and left alone.

## The Target Layout

```
api/src/slices/{group}/{slice}/
├── {slice}.prisma
├── {slice}.module.ts                 # { provide: I{Slice}Gateway, useClass: {Slice}Gateway }
├── {slice}.controller.ts             # injects the service, or the abstract gateway for pass-through CRUD
├── index.ts                          # the slice's public contract
├── domain/
│   ├── index.ts
│   ├── {slice}.types.ts
│   ├── {slice}.gateway.ts            # abstract class — the DI token
│   ├── {slice}.service.ts            # business rules (optional for pure CRUD)
│   └── {slice}.errors.ts
├── data/
│   ├── {slice}.gateway.ts            # flat: Prisma and/or repositories + mapper
│   ├── {slice}.mapper.ts             # flat: sync toData / toCreate / toUpdate
│   └── repositories/                 # the only subfolder of data/
│       └── {name}/                   # one folder per repository
│           ├── {name}.repository.ts  # imports its SDK and @nestjs/common, nothing from domain/
│           ├── {name}.types.ts       # the repository's own types
│           └── {name}.loader.ts      # optional private helpers
└── dtos/
    ├── index.ts
    ├── {slice}.dto.ts
    ├── create{Slice}.dto.ts
    ├── update{Slice}.dto.ts
    └── filter{Slice}.dto.ts
```

### `data/`, precisely

`data/` holds the slice's **gateway and mapper as flat files** and exactly **one subfolder, `repositories/`**, where every repository has its own folder with the class, its types file and any private helpers. The mail slice in the starter kit is the reference:

```
setup/mail/data/
├── mail.gateway.ts                   # SmtpMailGateway extends IMailGateway
├── mail.mapper.ts
└── repositories/
    └── smtp/
        ├── smtp.repository.ts        # wraps nodemailer
        └── smtp.types.ts
```

The misplacements that come up most often, and the fix for each:

| You find | Do |
|---|---|
| `data/gateways/`, `data/mappers/` | Flatten into `data/`; delete the folders and their barrels |
| Several `*.gateway.ts` in one `data/` | Two slices glued together → split; or one gateway over `repositories/*` (see [Gateways](/backend/gateways)) |
| `data/{slice}.repository.ts` that calls Prisma | Merge its queries into the gateway and delete it. Prisma is the repository |
| `data/repositories/stripe.repository.ts` as a flat file | `data/repositories/stripe/stripe.repository.ts` + `stripe.types.ts` |
| `data/driver/`, `data/clients/`, `data/adapters/` holding an SDK wrapper | It is a repository: `data/repositories/{name}/`, class `{Name}Repository` |
| Repository returns SDK types or `any` and the gateway passes them on | Add `{name}.types.ts`; the mapper converts to domain types |
| Repository imports `../domain` or the slice mapper | It has become a second gateway; move that code into the gateway |
| Repository reads `ConfigService`, tenant or feature flags | The gateway passes plain arguments in |
| `data/index.ts` re-exporting the concrete gateway | Delete it; it invites `controller → data` imports |

Other recurring smells: `interface IUserGateway` instead of an abstract class, `StripeService` in `domain/` (it is a repository plus mapping in the gateway), a controller injecting `PrismaService`, a service importing a concrete gateway, a business rule inside a gateway or mapper, an `async` mapper, a plural slice folder, a kebab-case DTO file name, `HttpException` thrown from `domain/`.

## The Workflow

### 1. Audit

Get the baseline before touching anything:

```bash
cd api
bun run check       # boundary check: group direction, cycles, data/ imported from controller or domain
bun run typecheck
bun run test
```

Then go file by file and write a table: path → what it actually is → canonical path → action. The [Boundary Check](/standards/boundary-check) finds import-direction violations; everything in the tables above is for the hand audit.

### 2. Plan

Write `PLAN.md` with a move table (from → to), new files, deletions, code moves (same logic, new home), import rewrites, module changes, the order (lowest dependency group first, one slice per commit), the verification commands and **Found, not done**. An approved refactor task authorizes the moves; stop for a decision only if the plan changes scope.

### 3. Execute

In this order, running `bun run typecheck` after each step:

1. `git mv` the files; fix the `// @layer` / `// @type` headers.
2. Create the repository folders, pull types into `{name}.types.ts`, strip every `../domain` import from repositories.
3. Delete Prisma wrappers: paste their queries into the gateway methods unchanged.
4. `interface` → `abstract class`; concrete gateway `extends` it; module `provide:` the class.
5. Rules up into the service, I/O down into the gateway, both unchanged.
6. Rewrite imports; remove barrels that only served the old folders.
7. Update module providers and exports.
8. Move specs with their subjects; change import paths only. A test that now fails means behaviour changed: fix the move, not the test.

While refactoring, do not rename routes, `operationId`s or DTO fields, add validation or logging, touch `*.prisma` or migrations, reformat files you did not move, or delete a test because it stopped compiling.

### 4. Verify and Report

```bash
cd api
bun run check && bun run typecheck && bun run test && bun run build
git diff --stat                               # only the slice
git diff -- '*.prisma' 'prisma/' 'dtos/'      # empty for a pure refactor
```

Report what moved, what was deleted, what is new, which code moved where, the check numbers before and after, what was not verified, and what was found but not done. A green `check` means the three boundary rules hold, not that the slice is CleanSlice; the hand audit is what covers the rest.

Commit as `refactor(api/{slice}): …`, never mixed with `feat` or `fix`.

## Frontend

The same workflow applies to `app/slices/{slice}`: state lives in `stores/{slice}.ts`, every component folder has a `Provider.vue` entry, and the generated SDK under `data/repositories/api/` is never edited. See [Frontend Slice Structure](/frontend/slice-structure) and [Component Logic](/standards/component-logic).

## Related

- [Slice Structure](/backend/slice-structure)
- [Gateways](/backend/gateways) and [Mappers](/backend/mappers)
- [Boundary Check](/standards/boundary-check)
- [Git Commits](/standards/git)
