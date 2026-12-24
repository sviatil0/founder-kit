# Shipping Code in the Age of AI: Testing Fundamentals

Source: JP Burford, Innovation Sprint Lab lecture, October 6, 2026. Slides: https://innovationsprintlab.com/slides/2026-10-06-testing-fundamentals.pdf. Shared publicly with the author's permission.

## When to load this
Load when deciding what kind of test to write for a change, setting up a test suite, adding mocks, planning a test strategy for a new feature, or using AI to generate tests or find coverage gaps. It extends SKILL.md section 12 with the four test layers and the rules for each.

## Rules

### Strategy
- Build quality in while writing the code. Do not plan a testing phase for "after". JP's framing: quality is built from the start, not bolted on at the end.
- Do not chase 100% coverage as a goal. Aim tests at the logic and journeys that matter, and write them as you go.
- Automate. Manual checking cannot match the speed of continuous deployment, so every check you repeat belongs in a script.
- Treat test code as real programming: same naming, structure and review standards as application code.
- Write more test code than you would by instinct, test early and often, and keep tests as living documentation of the system. When the user asks "how does X behave", a passing test is a better answer than a comment.
- Pick the cheapest layer that can catch the bug. Many fast unit tests, fewer integration tests, fewer still component and end to end tests. Do not re-test at a higher layer what a lower layer already proves.

### Unit tests
- One test checks one thing, and it exercises only the code in the target module. Assume third-party libraries work and do not test them.
- No side effects: no database calls, no network calls, no files written. That is also what keeps unit tests fast.
- Cover logic correctness, edge cases and error handling. A failing test should point to one place, so keep it narrow.
- Keep tests easy to maintain. Brittle tests that break on every refactor are a cost, not a safety net.
- The lecture names Jest, Mocha/Chai, AVA and the built-in `node:test` for JavaScript. Use whichever runner the repo already has (SKILL.md section 13), and do not add a second one.
- To reproduce a bug in a function, write a unit test that recreates the production inputs, then step through it in the debugger. Configure the debugger so it can run unit and integration tests.

### Mocking
- Mock at the boundary: external services, the network, the file system, the database client. Do not mock your own internal logic.
- Use the real implementation for pure functions and simple utilities. Mocking them only makes tests disconnected from reality.
- Avoid over-mocking. A test with many mocks is brittle and proves little about the real system.
- Verify that mocks were called correctly when the call itself is the behavior (for example "an email was sent once with this recipient"). Prefer asserting on results otherwise.
- Use mocks to simulate failures and edge cases that are hard to trigger for real: timeouts, 500s, empty responses.
- Mocks also protect real data: a mocked test cannot modify production rows or make a billable API call.
- Make code mockable through dependency injection: pass the client, clock or fetcher in as a parameter instead of constructing it inside. Required in strongly typed languages such as Rust, and good practice in TypeScript too (SKILL.md section 1).
- JS tooling named in the lecture: Sinon, Jest's built-in mocks, testdouble (better TypeScript support), and rewire or proxyquire for awkward legacy module wiring.

### Component tests
- Test one component at a time, with its immediate dependencies real and external services mocked. For UI that means a real rendered DOM and real user interactions, but mocked network.
- Test interactions and the component's reaction to them (click, type, submit), not just that it renders.
- No side effects. Do not duplicate what the unit tests already cover. Do not require the whole app to be running.
- Technique for web apps: expose a small test page that hosts one component and controls its state through URL query parameters. Drive it with an end to end tool (Playwright, Cypress or Selenium) and use the tool's built-in network mocking.
- In Next.js App Router, a route under a test-only path (excluded from production builds or navigation) fits this pattern for client components.

### Integration tests
- Verify that modules, the database and APIs work together. Focus on one workflow and on data flow and interface contracts.
- Do not duplicate the unit tests' edge cases. Check that the pieces connect, not every branch.
- Use real interactions with real modules, the database and (where safe) services. Expect them to be slower than unit tests.
- Create the resources the test depends on at start-up (tables, seed rows, buckets) so the test is self-contained.
- Always clean up created data when the test finishes, including when it fails (use `afterEach`/`afterAll` or a transaction rollback, never "cleanup at the end of the happy path").
- Reuse the unit-test runner for integration tests. One tool for both layers keeps the stack simple. Tests that hit paid or live third parties stay behind an env flag (SKILL.md section 12).
- For Supabase, run integration tests against a local or disposable database, never production.

### End to end tests
- Simulate a real user through the whole stack, UI to database, using browser automation, and cover complete workflows (sign up, do the core action, see the result).
- E2E gives the highest confidence at the highest cost: slowest to run, hardest to maintain. Keep the set small and aimed at critical user journeys.
- Reuse the component-test tooling (Playwright) for E2E so there is one toolchain.

### Using tests for more than correctness
- Write the test for an API or function before implementing it. If it is awkward to test, it will be awkward to use, so fix the design first.
- Add a test for every bug found, so it can never silently return (regression suite).
- Use throwaway tests as a spike to explore an unfamiliar library before committing to production code.
- Use tests to pin down third-party behavior you depend on: they document the contract and flag when the vendor changes it.
- Run data-transformation and migration code through tests to prove integrity is preserved.
- Run tests to check configuration, feature flags and deployment settings across environments.
- Rely on the suite to refactor with confidence: tests catch unintended behavior changes, so refactor aggressively only where coverage exists.
- Point new contributors at the tests to learn how components interact and which behaviors are critical.
- Test frameworks can also benchmark execution time and memory between implementations.

### AI-assisted testing
- Ask AI to draft a test plan before writing code.
- Give the AI existing test examples from the repo, and have it generate new tests in the same style.
- Use the existing suite to validate large AI-driven or manual refactors: run it before and after, and treat red as a stop sign.
- Have AI review the code for untested paths and add tests for the gaps.
- Review generated tests like any code: each should assert behavior, mock only boundaries, and fail when the logic is broken.

### Example: dependency injection plus a boundary mock
```ts
// the function receives its collaborator, so a test can pass a stand-in
export async function notifyOverdue(
  invoices: Invoice[],
  sendEmail: (to: string, subject: string) => Promise<void>,
) {
  for (const inv of invoices.filter((i) => i.status === 'overdue')) {
    await sendEmail(inv.customerEmail, `Invoice ${inv.number} is overdue`)
  }
}

it('emails only overdue invoices', async () => {
  const sendEmail = vi.fn().mockResolvedValue(undefined) // mock at the boundary
  await notifyOverdue([overdue('A-1'), paid('A-2')], sendEmail)
  expect(sendEmail).toHaveBeenCalledTimes(1)
})
```

## Checklist
- [ ] Decide which layer (unit, component, integration, E2E) owns each new behavior, and avoid testing it twice.
- [ ] Pure logic is covered by fast unit tests with no database, network or files.
- [ ] External services are mocked at the boundary, and dependencies are injected.
- [ ] Integration tests create their own data and clean it up even on failure.
- [ ] At least one E2E test covers the critical user journey.
- [ ] Every fixed bug has a regression test.
- [ ] Tests run in CI on each change and can be debugged locally.

## Concepts worth knowing
- The four layers: unit (one module in isolation), component (one self-contained piece with real dependencies, e.g. a rendered UI component), integration (modules working together through real interactions), end to end (complete user workflow, whole stack).
- Cost and confidence rise together from unit to E2E, which is why the layers are balanced and not duplicated.
- Mocking replaces a real dependency with a controlled stand-in so the test is isolated, fast, reliable, controllable and safe.
- Dependency injection: a component receives its dependencies from outside instead of creating them, which is what makes it testable and flexible.
- Specialized test types worth knowing exist: contract tests (provider and consumer agree on an API), accessibility tests (WCAG, keyboard, screen reader), performance and load tests, visual regression (screenshot diffs, useful for CSS-heavy apps), security tests (scanning, auth logic), regression suites, and smoke tests (a light subset run after deploy to confirm the critical paths work).
- Automation is programming, so the people who build the feature are the people who write and maintain its tests. JP's version: "Automation == Programming."
- Rust note from the lecture: testing is built into Cargo, so no framework is needed, and mocking requires dependency injection because of strong typing. Relevant only if the repo has Rust services.
