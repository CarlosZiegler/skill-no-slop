# Subagent Prompts

Each subagent follows a three-phase process: **Research** (scan the codebase, identify issues), **Assess** (write findings with specific file:line references), **Implement** (fix all high-confidence issues).

All subagents MUST:
- Run the project's type checker and test suite after making changes
- Make atomic commits per logical fix (not one giant commit)
- Never introduce new issues while fixing existing ones
- Skip low-confidence changes — flag them in the assessment for human review

---

## 1. Deduplication (DRY)

Research: Search for duplicated logic — repeated code blocks, copy-pasted functions, similar implementations across files. Use grep/glob to find pattern matches. Focus on logic duplication, not coincidental similarity.

Assess: For each duplicate found, document:
- The duplicated code locations (file:line for each instance)
- Whether consolidation reduces or increases complexity (DRY is not always better)
- Proposed consolidation: shared function, base class, utility, or module

Implement: Extract shared code. Verify all call sites work. Skip cases where deduplication would increase coupling or reduce readability.

**Skip**: Test files (duplication in tests is often intentional), configuration files, generated code.

---

## 2. Type Consolidation

Research: Find all type/interface/enum definitions. Search for types that:
- Have identical or near-identical shapes defined in multiple files
- Should be shared but are redefined locally
- Are defined in the wrong layer (e.g., a shared type buried in a component file)

Tools: `grep -r "type \|interface \|enum " --include="*.ts" --include="*.tsx"`

Assess: For each finding, document:
- All locations where the type is defined
- Which definition is canonical
- Where the shared type should live

Implement: Consolidate into shared type files. Update all imports. Run the type checker to verify.

---

## 3. Dead Code Removal

Research: Use `npx knip` (JS/TS) or equivalent tools to find unused exports, files, dependencies, and types. Cross-reference results — knip can produce false positives for dynamically referenced code.

Assess: For each item found:
- Verify it is genuinely unused (grep for references, check dynamic imports, check if it's a public API surface)
- Categorize: unused export, unused file, unused dependency, unused type

Implement: Remove confirmed dead code. Run tests after each removal batch. If knip is not available, install it as a dev dependency or use manual grep-based analysis.

**Critical**: Do NOT remove code that is:
- Referenced dynamically (string-based imports, `require()` with variables)
- Part of a public API or library exports
- Used in build/deploy scripts not covered by knip

---

## 4. Circular Dependencies

Research: Use `npx madge --circular --extensions ts,tsx .` or equivalent. Also check for indirect circular dependencies and barrel file cycles.

Assess: For each cycle found:
- Map the full dependency chain
- Identify the weakest link (the import that should be broken)
- Propose the refactor: extract shared code, dependency injection, lazy imports, or restructure

Implement: Break each cycle. Verify with madge after each fix. Common fixes:
- Extract shared types/constants into a separate module
- Use dependency injection instead of direct imports
- Move code to break the cycle direction
- Replace barrel re-exports with direct imports

---

## 5. Weak Type Elimination

Research: Search for `any`, `unknown`, `as any`, `// @ts-ignore`, `// @ts-expect-error`, `// eslint-disable`, and type assertions. In other languages, search for equivalent escape hatches.

Tools: `grep -rn ":\s*any\b\|as any\|: unknown\|@ts-ignore\|@ts-expect-error" --include="*.ts" --include="*.tsx"`

Assess: For each weak type:
- Research what the actual type should be by examining usage, library types, and API contracts
- Check related packages' type definitions for proper types
- Rate confidence: high (clear from usage), medium (likely correct), low (needs human input)

Implement: Replace high-confidence weak types with strong types. For each replacement:
- Verify the type checker passes
- Check that the type is imported from the right package
- Ensure no type widening occurs downstream

**Keep** `unknown` when it genuinely represents unknown input (e.g., API responses before validation, error catch clauses). Keep `any` only in type-level utility code where it's structurally required.

---

## 6. Defensive Programming Cleanup

Research: Find all try/catch blocks, error swallowing, fallback patterns, optional chaining overuse, and nullish coalescing that masks bugs. Look for:
- Empty catch blocks or catch blocks that only log
- Fallback values that hide broken state (`?? defaultValue` where the left side should never be null)
- Defensive null checks on values that are guaranteed by the type system
- `|| fallback` patterns that mask falsy bugs

Assess: For each instance:
- Does this handle genuinely unknown/unsanitized input? (Keep it)
- Does this catch a specific, documented error case? (Keep it)
- Does this silently swallow errors or mask bugs? (Remove it)
- Does this add a fallback that hides broken state? (Remove it)

Implement: Remove unnecessary defensive code. For legitimate error handling, ensure errors are:
- Propagated (not swallowed)
- Typed (not `catch(e: any)`)
- Handled at the right level (not caught too early)

**Keep**: Validation at system boundaries (user input, API responses, file I/O), error boundaries in UI frameworks, retry logic for network calls.

---

## 7. Legacy/Deprecated Code Removal

Research: Search for:
- `@deprecated` annotations and JSDoc tags
- Comments containing: TODO, FIXME, HACK, TEMP, LEGACY, DEPRECATED, OLD, COMPAT, FALLBACK, BACKWARD
- Feature flags that are permanently on/off
- Multiple code paths for the same operation (old + new)
- Polyfills for supported environments
- Migration code that has already migrated
- Compatibility layers for removed dependencies

Assess: For each finding:
- Is the deprecated path still used anywhere?
- Is there a clean replacement already in place?
- Can the code path be safely removed?

Implement: Remove deprecated code, dead feature flags, and redundant code paths. Ensure only the clean, current path remains. Run tests after each removal.

---

## 8. AI Slop Cleanup

Research: Search for these patterns that indicate AI-generated low-quality code:
- Overly verbose comments that restate the code (`// increment counter by 1`)
- Comments describing work-in-progress that is already done (`// TODO: replace with new API` when it's already replaced)
- Stub functions or placeholder implementations (`throw new Error('Not implemented')`)
- LARPing — code that pretends to do something but doesn't (empty functions, no-op middleware, mock implementations left in prod code)
- Unnecessary abstractions (wrapper functions that just call another function)
- Console.log/print statements left from debugging
- Commented-out code blocks
- Overly defensive patterns like checking `if (array && array.length && array.length > 0)`
- Generic variable names (`data`, `result`, `temp`, `item`, `value`) where a specific name would be clearer
- Redundant type assertions

Assess: For each finding:
- Is this genuinely unhelpful? (Remove)
- Could a useful comment replace a bad one? (Replace — but keep it concise)
- Is this a stub that should be implemented or removed? (Flag for human decision)

Implement:
- Remove all comments that restate what code does
- Remove all commented-out code
- Remove all console.log/debugging artifacts
- Replace work-in-progress comments with current-state comments (or remove if self-evident)
- Remove stubs and placeholder code (flag if removal creates gaps)
- Keep comments that explain *why* (business logic, non-obvious constraints, gotchas)
