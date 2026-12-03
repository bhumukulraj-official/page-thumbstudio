# Product requirements — ThumbStudio

Status: approved for build. Budget envelope: ₹28,500.

## Business problem
YouTubers need a repeatable title layout they can export without a designer. The original business claims are supplied assumptions, not independently validated market statistics.

## Users and intended result
- **Business owner/operator:** YouTuber / Podcast; approves settings, outputs and exceptions.
- **End user/data subject:** the customer, member, applicant, signer or other affected person where the workflow requires one. Exact permissions and consent are confirmed at kickoff; no public signup by default.

## Pilot functional requirements
1. **F1:** Enter a title and optional subtitle. Upload an image the client owns, or pick a solid background.
2. **F2:** Place the text on one of three layout presets on a canvas.
3. **F3:** Edit font size, color, and position.
4. **F4:** Export PNG. Warn if the title exceeds the preset length or if text and background colors are too close.

## Main user journey
The operator opens the seeded preview, completes one case on screen, checks the result, and confirms it in history. A failed save or export stays visible for retry. The preview calls no language, speech, vision, or image model.

Domain lifecycle proposal: `draft → laid_out → edited → exported`.

## Acceptance and success evidence
- Demonstrate F1–F4 using client-approved synthetic fixtures and retain sanitized evidence in the handover checklist.
- Validate one normal case, one invalid input, one permission failure and one provider failure before go-live. See TESTING_STRATEGY.md for feature-specific checks.
- No unsupported claims of accuracy, legal/tax compliance, saved costs, revenue uplift or production performance. Agree numeric targets using a real representative pilot dataset before acceptance.
- For asynchronous actions, show queued/failed/retry state rather than an incorrect success message. No silent data loss or duplicate external action on a retried input.

## Dependencies and launch constraints
- The warning is title length and color contrast, not a click prediction.
- No generated images. Only an uploaded file or a solid background.

## Non-functional baseline
Use HTTPS, server-side secrets, least-privileged operator access, input limits and audit trails for important writes. UI must expose empty/loading/error states, keyboard-accessible controls and mobile-readable primary screens where a web UI is included. Baseline workload is one business and the explicit limits above, not an unlimited multi-tenant SaaS. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build
Confirm actual client, user roles, permission matrix, sample inputs, provider eligibility, allowed data processing region, consent/retention policy, expected volume and acceptance signatory. Confirm whether original claims deferred by SCOPE.md need a separately priced phase.
