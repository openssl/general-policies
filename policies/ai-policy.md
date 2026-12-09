# OpenSSL AI Code and Documentation Contribution Policy

## Overview

OpenSSL welcomes contributions from all developers, including those who use
AI-assisted code generation tools. This policy sets out the rules for using
such tools when creating commits for submission to OpenSSL. It applies to
anyone that creates such commits (including both project committers and
non-committers).

This policy applies to all public OpenSSL repositories, including all
repositories under [https://github.com/openssl](https://github.com/openssl).

These rules exist to protect OpenSSL's users, its license integrity, and the
legal clarity of its codebase.

---

## The Two Core Requirements

If a **non-trivial portion** of your submission has been created using an
AI tool, you must:

1. **disclose your use in your PR description or in a PR comment** at least as a simple sentence or two, and
2. **have signed a Contributor License Agreement (CLA) that includes the AI clauses.**

Both requirements apply together. Neither alone is sufficient.

---

## 1. Disclosing AI Contributions

### What counts as "non-trivial"?

A non-trivial portion of a submission has been created with an AI tool when it
has generated meaningful code, logic, or documentation — not merely assisted
with trivial tasks like autocompletion of a single line, reformatting, or
spell-checking.

If in doubt, treat it as a non-trivial contribution.

### How to disclose it

Add a small paragraph (one sentence or two should suffice) describing what
kind of assistance you used, and to what degree the submitted changes were
generated versus written by humans (vague terms like "mostly", "equally"
are acceptable).

Example 1:

> Generated with the use of an LLM, following detailed prompts to tell the
> agent what needs to be done and how.

Example 2:

> Generated with the use of an LLM, following a prompt with a rough idea,
> and thorough reviews and modifications of the result.

We also accept more thorough descriptions, citations of prompts, or summaries
of a series of prompts for a more complex conversation with the agent.

### Where to put it

A short description goes into the PR description.  A longer description is
better placed in a follow-up comment.

---

## 2. The CLA Requirement

OpenSSL has issued a new version of its [CLA](https://openssl-library.org/policies/cla/),
which includes clauses related to AI. Before submitting any contribution that
includes non-trivial AI-generated content, you must have signed this new CLA.

Signing the old CLA is **not** sufficient for AI-assisted contributions, even
if you have previously signed it. You must sign the new CLA in full — it is
not possible to simply agree to the AI clause in isolation.

The old CLA remains valid for contributions that do not include non-trivial
AI-generated content. If you are not using AI assistance, there is no need to
re-sign.

The new CLA requires that you confirm you have the right to submit the
AI-generated content and that you accept full responsibility for it.

---

## Your Responsibility

**You are responsible for everything you submit, whether or not AI helped
write it.**

This means:

- **Review all AI-generated code** before submitting it. Do not submit
  output you have not read, understood and tested.
- **Ensure correctness.** AI tools can produce plausible-looking but
  incorrect, insecure, or inefficient code. Security is critical to OpenSSL —
  AI-generated code must meet the same standards as any other contribution.
- **Avoid copyright violations.** Do not submit AI-generated code if you have
  reason to believe it reproduces third-party copyrighted material.
- **Check for test coverage.** AI-generated code must be accompanied by
  appropriate tests, just like any other contribution.

The OpenSSL project maintainers may reject or request revision of any
submission, including AI-assisted ones, that does not meet project standards.

---

## What This Policy Does Not Do

This policy does **not** prohibit the use of AI tools. You are free to use
whatever tools help you contribute effectively.

This policy does **not** create a lower bar for AI-assisted contributions.
All code is held to the same quality, legal and security standards regardless of
how it was written.

This policy does **not** permit submissions where no human has reviewed the
content. AI tools may assist, but a human must direct the work, review the
output, and be accountable for what is submitted.

---

## Summary

| Situation | What you must do |
|---|---|
| AI tool used to write non-trivial parts of the submission | Add a description in the PR, either in the PR description or as a separate PR comment |
| AI only used to help with trivial tasks (e.g. single-line completion, spell-check) | No special action required |
| Unsure whether the contribution is "non-trivial" | Disclose it anyway |

---

## Questions

If you are unsure whether your use of AI tools requires a disclosure, or if you
have questions about the CLA, please ask in the
[OpenSSL GitHub Discussions Q&A forum](https://github.com/openssl/openssl/discussions/categories/q-a)
before submitting.
