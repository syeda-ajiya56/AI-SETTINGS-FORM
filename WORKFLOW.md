# AI Development Workflow Comparison

## Overview

This exercise compared two approaches to building the same account settings form. Round 1 used a single vague prompt, while Round 2 used a detailed specification with file references, constraints, expected behavior, accessibility requirements, edge cases, and a verification step.

## Round 1: Vague Prompt

The first prompt only asked AI to create a settings form with Full Name, Email, Password, Confirm Password, basic validation, a professional responsive design, and no dependencies. The result was functional and passed the manual validation tests. It included name and email validation, optional password validation, password strength feedback, show/hide controls, a saving state, and a success message.

However, the implementation relied more heavily on visual behavior and did not explicitly connect validation errors to their inputs with ARIA attributes. This was an important accessibility gap discovered during review.

## Round 2: Precise Prompt

The second prompt referenced the existing `index.html` and specified exact validation rules, accessibility requirements, expected behaviors, edge cases, and a verification process. The AI added `aria-describedby`, `aria-invalid`, `aria-required`, accessible names and states for password visibility buttons, `role="status"` for the success message, `aria-busy` during saving, and `type="email"` for the email field.

It also added touched-field handling, whitespace trimming, and stronger handling of password edge cases. The diff showed 125 insertions and 34 deletions in `index.html`, demonstrating that the second approach required substantial but targeted refinement rather than rebuilding the project from scratch.

## Correctness and Edge Cases

Both versions handled the core validation behavior, but Round 2 explicitly addressed edge cases such as missing letters or numbers in passwords, empty optional password fields, whitespace, mismatched passwords, and focusing the first invalid field.

Round 2 was verified with 51 automated assertions using jsdom, with all assertions passing. Browser rendering and screen-reader behavior were not fully verified in the AI environment, so those remained manual checks.

## Accessibility and Review Effort

Round 2 required more planning initially, but it reduced review effort because the expected behavior and verification criteria were defined before implementation. The first round required more manual inspection to identify missing accessibility relationships.

One AI mistake I caught was that the original implementation displayed validation errors visually but did not explicitly associate those error messages with the corresponding inputs using `aria-describedby`. The second prompt specifically addressed this issue.

## Lessons and Workflow Rules

The main lesson is that AI output should not be accepted blindly. Specific requirements, constraints, edge cases, and verification instructions produced a more reviewable and accessible result.

For future work, I will define expected behavior before implementation, reference the exact files being changed, require accessibility states for interactive validation, and require AI to report what it actually tested rather than claiming unverified results.