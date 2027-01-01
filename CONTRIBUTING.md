# Contributing to valet

Thanks for helping improve `valet`!

## Local Setup

```sh
git clone https://github.com/tedin7/valet.git
cd valet
blood check && blood test
```

## Pull Request Checklist

1. **One focused change per PR.** Keep diffs small and easy to review.
2. **Protect behavior with tests.** Include a test that fails before your fix and passes after.
3. **Preserve safety invariants.** Do not weaken bounds checks, privacy rules, or `caps: []` declarations.
4. **Verify before pushing.** Run `blood check && blood test` and report the exact output.
5. **No secrets or personal paths.** Keep configs, tokens, and private logs out of commits.

## Reporting Bugs

Open an issue at https://github.com/tedin7/valet/issues with:
- Version/commit (`git rev-parse --short HEAD`)
- OS / toolchain version
- Minimal reproduction command and observed output
