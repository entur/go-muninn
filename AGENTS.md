# Agent instructions

Use ASD-STE100 (Simplified Technical English) for all English text, including PR descriptions.

## Public content

Publish only what users and contributors need for this library.
Keep internal links, project identifiers, deployment details and real user data
out of files, commits and pull requests. Use synthetic data in examples and tests.

## Lean code and tests

- Make the smallest clear change that meets the requirement. Prefer the standard library.
- Add an option, interface or helper only when the current code needs it.
- Test observable behavior, error cases and security boundaries. Add a regression test for each bug.
- Before review, remove unused code and combine duplicate test cases.

## Repository settings

Use GitHub rulesets. Do not use classic branch protection.

## Pull request descriptions

Keep the complete description under 4,000 UTF-8 bytes after JSON encoding.
Include the footer in this count.
