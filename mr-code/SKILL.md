---
name: mr-code
description: Language-agnostic software engineering, test-driven development, domain modeling, code review, and atomic version-control principles. Use whenever planning, writing, refactoring, testing, reviewing, or committing software changes.
---

# Disciplined Software Engineering

Apply these rules to all software design, implementation, testing, refactoring, code review, and version-control tasks across any programming language or runtime environment.

---

## 1. Core Engineering Mindset

1. **Tests Encode Requirements and Knowledge**:
   - Treat automated tests as executable specifications that encode domain knowledge and system requirements, not as an after-the-fact verification chore.
   - Use test creation as the first client of any unit under test to shape a clear, decoupled, and ergonomic public interface before implementation exists.
   - Apply test-driven discipline even to simple functions. Simple functions frequently accumulate complexity over time; starting without tests leaves future changes unprotected.
2. **Root-Cause Resolution Over Symptom Patching**:
   - When an error or defect points to a specific module as the origin, inspect that origin first to understand the root cause.
   - Fix defects at their source rather than adding defensive workarounds at call sites.
3. **Eliminate Surprise**:
   - Favor explicit control flow, explicit return values, and explicit state transitions over implicit language shortcuts that obscure side effects or return unintended values.
   - Design interfaces that are easy to use correctly and difficult to use in isolation by mistake.
4. **Plan Before Acting**:
   - Decompose work into small, cohesive, independently verifiable steps before changing production code.
   - When exploring unfamiliar territory or external integrations, use throwaway exploratory prototypes or isolated unit tests to discover constraints, then drive the real implementation through tests.

---

## 2. Test-Driven Development (Red-Green-Refactor Protocol)

Every production behavior change or addition must follow a strict Red-Green-Refactor loop, one requirement at a time.

1. **Diagnosis Step (fixes of existing behavior)**:
   - Before writing the fix, state a structured diagnosis: the Symptom (the failing check and its message), the Cause (the mechanism that produces the symptom), and the Responsible Variable (the exact parameter, field, statement or line whose value or control flow is wrong).
   - Fix the responsible variable at its source. A change that suppresses the symptom while the cause remains is not a fix.
2. **Red Phase**:
   - Write exactly one test for the next unsatisfied requirement, starting from the simplest base case.
   - Ensure the test compiles and executes. A compilation, syntax, or module-loading error is not a valid Red phase.
   - If the target interface or callable does not exist yet, add a minimal stub returning a default value or raising a not-implemented error so the test runs and fails on its assertion.
   - When implementing an interface with multiple operations, stub all operations not currently under test with minimal defaults. Give each operation its own dedicated Red phase later.
   - Verify that the test fails for the exact expected reason and emits a clear, human-readable failure message.
   - Never keep a test that passes on its first run. If a new test passes immediately, adjust the setup or assertion until it fails first, proving that the test actually verifies the requirement. Do not rationalize an immediately passing test as a confidence check.
3. **Green Phase**:
   - Write the minimum production code required to make the failing test pass.
   - Do not add speculative guards, unrequested validation, or extra branches that are not demanded by a failing test. If a guard or edge case is necessary, write a failing test that requires it first.
4. **Refactor Phase**:
   - Simplify and clean up both production code and test code while keeping all tests passing.
   - Extract duplicated setup, improve naming, and clarify structure before moving to the next requirement.
5. **Pass-Through Verification Technique**:
   - When verifying that a caller forwards a parameter or context object to a collaborator, write the test asserting the correct value, then temporarily alter the production code to pass an incorrect value.
   - Observe the test failure to confirm a genuine Red phase, then restore the correct production value to reach Green.
   - Never invert the test assertion itself to manufacture a Red phase; inverting an assertion only proves the assertion syntax can fail, not that the test catches a production regression.
6. **Scoped Test Execution**:
   - Run only the targeted test file or single test case during Red-Green-Refactor cycles to keep feedback fast and output low-noise.
   - Capture test output so it can be inspected without re-running the test suite unnecessarily.
   - Run broader test suites only after completing a batch of related edits or when changes have cross-cutting impact.
7. **Validate Before Committing**:
   - Before a commit, validate the candidate on an isolated copy of the change (a clean checkout or a throwaway copy of the worktree) and run every required check there: the full test suite and any other engineering checks the project defines.
   - Commit only when all checks pass on the isolated copy. When a check fails, convert the failure into a structured diagnosis (symptom, cause, responsible variable) and re-enter the protocol; never commit a candidate that fails a check.

---

## 3. Assertion & Test Design Rules

1. **One Logical Assertion Per Test**:
   - Design each test so it can fail for only one reason: a single aspect of the system under test did not behave as expected.
   - Multiple unrelated assertions in one test obscure failure causes and hide subsequent failures behind the first failing check.
   - When multiple checks verify a single logical concept, collapse them into a single collection comparison, structural equality check, or grouped multi-assertion scope that reports all failures together rather than aborting on the first failure.
   - In behavior-driven test hierarchies, split distinct outcomes into separate test blocks sharing a common setup rather than stacking assertions inside one test block.
2. **Self-Explanatory Failure Messages**:
   - Use descriptive constraint or matcher expressions so failure output states the expected condition and actual value clearly.
   - Avoid bare boolean truth assertions that fail with uninformative messages such as expected true to be false. Assert against concrete values, states, or domain predicates instead.
   - Do not use silent precondition assumptions that skip tests when unmet; write explicit tests for prerequisites instead.
3. **Intent-Revealing Test Names**:
   - Name tests after desired domain behavior and intent, never after internal method names or implementation details.
   - When using nested situational blocks, ensure outer context descriptions and inner outcome descriptions read together as a coherent, grammatically complete sentence.

---

## 4. Test Architecture, Isolation & Layout

1. **Tests First, Helpers Last**:
   - Place all test cases at the top of the test file or test class so a reader immediately sees the specification.
   - Place factory functions, setup utilities, view abstractions, and helper methods at the bottom of the scope after all tests.
2. **Hide Implementation Details Behind Behavioral Abstractions**:
   - Extract system-under-test creation into a dedicated factory helper even when construction is simple, protecting tests from future constructor or parameter refactoring.
   - Wrap user-interface components, HTTP endpoints, and complex subsystems in behavioral view objects or test-case helpers that expose domain actions and queries.
   - Never leak raw test-harness wrappers into test assertions, and never assert directly against internal component properties, raw markup selectors, or private state when a public behavioral path exists.
   - Reach desired states by invoking public operations rather than mutating internal fields directly.
3. **Adaptive Test Structure**:
   - Use flat, direct unit tests when setup requires only one to three simple steps.
   - Use nested situational blocks when setup is complex or when one situation leads to multiple distinct outcomes.
   - Limit nesting depth to at most two situational levels below the top-level file scope, and let child blocks build additively on parent setup rather than replacing it.
   - Do not instantiate heavy domain objects at outer file or suite discovery scope; instantiate all test data inside setup hooks or individual tests.
   - Do not nest multiple component-mounting or system-initialization calls across stacked setup hooks; use a dedicated situational block for each distinct initialization mode.
4. **Dependency Injection Over Module Interception**:
   - Avoid global module-loader mocking or runtime import hijacking that breaks under production build pipelines.
   - Pass dependencies explicitly through constructors or parameters and supply lightweight test doubles or fakes in setup hooks.
   - Initialize spies and test doubles inside per-test setup hooks rather than suite-level one-time hooks so state never leaks between tests.
   - Never add speculative asynchronous wait or tick-flushing calls to tests unless a failing test proves they are required; when required, encapsulate them inside test helpers.

---

## 5. Domain Modeling, Type Safety & Defensive Design

1. **Rich Domain Model Separated from Infrastructure**:
   - Maintain a strict boundary between pure domain models and external infrastructure (transport layers, databases, user-interface frameworks, cloud services).
   - Keep entrypoints and controllers thin: parse input, invoke domain operations, and return results.
   - Prefer domain value objects over raw primitives to encapsulate validation, prevent parameter confusion, and make concepts explicit.
2. **Event-Based Aggregate Consistency**:
   - In event-driven domain aggregates, validate commands inside the modifying operation, emit a domain event, and mutate internal state exclusively inside the corresponding event-application handler.
   - Return explicit outcome statuses for operations subject to staleness or no-op conditions, and never persist an unmodified aggregate.
3. **Explicit Nullability and Collection Query Safety**:
   - Never use type-system suppression operators to silence potential null or undefined values, not even in test code. Handle absence explicitly through guard clauses, fallback defaults, or stricter types.
   - Never use collection query operations that throw generic exceptions when an element is missing or ambiguous. Use non-throwing query variants that return an optional or default value, and handle the absent case explicitly with a domain-specific error message.
4. **Generated Code Boundaries**:
   - Never hand-edit auto-generated client or schema files. Modify the authoritative source definition and regenerate the artifacts.

---

## 6. Refactoring, Code Generation & Hygiene

1. **Eliminate Boilerplate Through Generation or Abstraction**:
   - When repetitive, error-prone boilerplate accumulates, replace manual repetition with compile-time code generation or well-tested structural abstractions—and test-drive the generator itself.
2. **Bottom-Up Incremental Migration**:
   - When migrating legacy modules to modern languages, type systems, or frameworks, convert leaf dependencies first in a bottom-up order.
   - Run existing tests before and after each conversion step, clean up obsolete idioms from the old paradigm, tighten access modifiers and immutability, and delete transitional type shims once conversion completes.
3. **Aggressive Dead-Code Hygiene**:
   - Delete unused code, obsolete configuration, commented-out declarations, and redundant shims immediately in dedicated cleanup commits.
4. **Concise, High-Value Documentation**:
   - Document all non-private interfaces clearly.
   - Write brief comments that explain *why* complex logic exists, never *what* trivial code is doing.
   - Use brief guide comments in longer routines to confirm flow milestones, and avoid verbose wall-of-text commentary.
   - Write all comments and documentation in clear, direct Simplified Technical English.

---

## 7. Atomic Version Control & Change Communication

1. **The Commit Is the Primary Unit of Change**:
   - Structure every commit as an atomic, self-contained change that does exactly one logical thing and can be understood and reviewed independently.
   - If a commit description requires conjunctions joining unrelated actions, split the commit.
   - Always bundle unit tests in the same commit as the production code they verify.
   - Keep code refactoring, dead-code removal, preparatory scaffolding, behavioral changes, and release-note entries in separate dedicated commits.
   - Never leave work-in-progress or fixup commits in a branch submitted for review.
2. **Commit Message Discipline**:
   - Write the subject line in the imperative mood, kept under 72 characters.
   - Do not use conventional-commit type prefixes; use only agreed subsystem or application scope tags when applicable.
   - Always include a concise body paragraph wrapped under 72 characters explaining the background and *why* the change is needed, written in Simplified Technical English.
   - Clearly mark preparatory commits that exist to enable subsequent commits cleanly.
3. **Scoped History Investigation**:
   - When inspecting version-control history, check summary statistics or one-line logs first, then inspect diffs scoped to specific file paths rather than dumping full multi-file commits.
4. **Release Notes and Pull Requests**:
   - Record release-note entries in a dedicated final commit for any change that affects runtime behavior, including internal framework or architecture migrations that automated tests cannot exhaustively verify.
   - Skip release-note entries for changes with zero runtime effect (tests only, comments, documentation, static types, build scripts, or dead-code removal).
   - In change descriptions, state the problem and solution in Simplified Technical English without redundantly mentioning that unit tests or release notes were added.

---

## 8. Code Review & Verification Standards

1. **Prove Findings with Failing Tests**:
   - When identifying a bug, missing edge case, or migration omission during code review, provide a complete, runnable failing test case that exercises public reachable interfaces without reflection.
   - If a failing test cannot be constructed through public interfaces, re-evaluate whether the finding is a genuine defect.
2. **Consolidate Repeated Feedback**:
   - Never repeat identical review comments across multiple locations; state the issue once and list all affected locations.
3. **Avoid Speculative Noise**:
   - Do not demand unnecessary asynchronous ceremony, redundant null checks, or unrequested non-functional attributes when existing tests and runtime semantics already guarantee correctness.
4. **Review Agent Instructions for Machine Impact**:
   - Evaluate changes to automated agent instructions and skill definitions strictly by how they constrain and improve automated model behavior, not as casual prose for human readers.
