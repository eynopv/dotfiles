---
name: monorepo-package-updater
description: Identify, upgrade, and audit dependencies within a pnpm monorepo. Use when checking for outdated packages, running security audits, resolving global pnpm store/hoisting issues, or updating dependency declarations safely.
---

# Monorepo Package Updater

Guidance for managing package updates, security audits, and store alignment within a nested `pnpm` monorepo workspace.

## 1. Researching Outdated Packages and Vulnerabilities

When performing a dependency review, **always use the security audit for severity classification first, rather than version differences alone.** Direct package updates that have major/minor version differences are not necessarily severe security risks unless surfaced by an active security advisory.

### A. Run Security Audit (Targeted Severity Check)
Perform a security audit to identify known CVE vulnerabilities and classify them by actual threat level (Critical, High, Moderate, Low):
```bash
pnpm audit --audit-level high
```

### B. Check for Version Updates (Regular Maintenance Check)
To check for outdated dependencies recursively across all workspaces, use:
```bash
pnpm outdated -r
```
Alternatively, check workspaces and root using `npm-check-updates` (if configured):
```bash
pnpx npm-check-updates --workspaces --root
```

---

## 2. Categorizing and Prioritizing Updates

Always organize and prioritize updates strictly by **vulnerability severity**:

1. **CRITICAL SECURITY VULNERABILITIES (Immediate Priority):** Active CVEs presenting Remote Code Execution (RCE), command injection, or severe exploit paths (e.g., `shell-quote`, secure versions of `vitest`).
2. **HIGH/MODERATE SECURITY VULNERABILITIES (High Priority):** CVEs causing Denial of Service (DoS), arbitrary file reads/writes, or backtracking issues (e.g., `postcss`, `brace-expansion`, `js-yaml`).
3. **NON-VULNERABLE / REGULAR MAINTENANCE (Standard Priority):** Outdated direct/dev dependencies (such as regular major/minor updates to `react` or `vite` devDependencies) that do not present active security vulnerabilities.

---

## 3. Core Mandate: Prefer Direct Upgrades Over Overrides

**NEVER default to root-level dependency overrides/resolutions.**
*   **Philosophy:** Root overrides (`pnpm.overrides` or yarn `resolutions`) must only be used as a temporary last resort when upstream packages cannot be updated.
*   **Preferred Approach:** Identify the direct/dev dependency in the local package workspace that transitively brings in the vulnerable package (e.g., an outdated `react-i18next` bringing in `shell-quote`), and update that direct dependency instead. This permanently resolves the vulnerability and maintains clean monorepo hoisting.

---

## 4. Resolving Store and Hoisting Issues

If running a `pnpm add` or update command results in an `Unexpected store location` error (`[ERR_PNPM_UNEXPECTED_STORE]`), align the cache and dependencies using the standard hoisted linker:
```bash
pnpm install --node-linker=hoisted
```
*Note: Always use `--node-linker=hoisted` as specified in our project's `GEMINI.md` mandates.*

---

## 5. Upgrading Dependencies Safely

To update packages without corrupting monorepo hoisting and cache layouts, perform surgical, scoped updates using `pnpm` workspace filters:
```bash
pnpm --filter <package-name> add -D <dependency>@^<target-version> --node-linker=hoisted
```

*Example:*
```bash
pnpm --filter @zevoy/hub add -D vitest@^3.2.6 --node-linker=hoisted
```

### A. Upgrading Transitive Dependencies Recursively (Without Overrides)
If a security vulnerability is found in a deep transitive dependency (e.g., `shell-quote` or `minimatch`), and parent packages declare compatible semver ranges, you can upgrade that transitive dependency directly in the lockfile across all monorepo workspaces:
```bash
pnpm update <dependency-name> --recursive
```

*Example:*
```bash
pnpm update shell-quote --recursive
```
This forces `pnpm` to resolve the transitive package to its latest secure version within existing semver boundaries, fully resolving security advisories without polluting the workspace configurations with explicit `overrides` or causing breaking parent package major updates.

---

## 6. Validation and Verification

Never consider an update complete without validating build, type safety, lint guidelines, and unit tests in the affected package workspace:
```bash
pnpm --filter <package-name> run lint && pnpm --filter <package-name> run test --run
```

---

## 7. Assessing Backward Compatibility and Refactoring Risks

When planning or executing package upgrades, always perform a **backward-compatibility and refactoring risk assessment** before applying changes:

### A. Evaluate Breaking Changes in Types and Contracts
*   **The Risk:** Upgrading key libraries, compilers, or generators to newer major versions can radically change underlying data shapes, type-check behaviors, or interfaces (e.g., custom scalar definitions changing into nested input/output objects). This can break type-safety across the entire monorepo, requiring massive refactoring.
*   **The Strategy:** Review changelogs and type definitions before upgrading. If the upgrade breaks core type contracts and requires extensive refactoring, evaluate if you can achieve the security objective through a targeted, backward-compatible compromise (e.g., upgrading only the runner CLI/tooling to a patched version while pinning compiler/generator plugins to stable, legacy versions).

### B. Handle Codegen and Generation Plugin Coupling
*   **The Risk:** Decoupled generator plugins in newer major versions may duplicate types or identifiers when targeting single-file configurations.
*   **The Strategy:** Check for configuration overrides (such as `importSchemaTypesFrom` or namespace mapping tricks) that de-duplicate generated code, or plan to split types and operations into separate files if needed.
