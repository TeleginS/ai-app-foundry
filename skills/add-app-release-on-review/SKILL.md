---
name: add-app-release-on-review
description: Submit an already uploaded iOS app version to App Review in App Store Connect. Use to create or finish an app review submission, attach the intended build, and save release metadata. Supports explicit draft-only preparation; not TestFlight beta review or GitHub code review.
---

# Submit an iOS App Release for Review

Create or reuse the intended App Store Connect version and send its submission to App Review. An invocation such as `ai-app-foundry:add-app-release-on-review X.Y.Z` requests submission, including the ordinary final **Submit for Review** action. Do not stop at an editable version or a draft and describe it as sent.

Honor an explicit prepare-only, draft-only, or check-only request: complete the requested preparation and report the remaining submission action. Existing authorization carries forward through the workflow; do not ask for another routine submission confirmation. Follow the host's requirements for authentication and any actual legal agreement or security prompt.

This workflow uses an existing uploaded build. Version edits, binary builds/uploads, GitHub releases, TestFlight distribution, and public App Store publication are separate stages. When those stages are also requested, coordinate with [publish-app-release](../publish-app-release/SKILL.md); do not infer them from a review-only request. Creating or editing this skill does not execute a submission.

## Identify the release and inspect existing state

- Resolve the application from the user's selected app checkout, named App Store Connect app, or verified release artifacts. Confirm the app's numeric Apple ID and bundle ID against that evidence. The plugin's own checkout is not the application source. Ask only if the intended app remains ambiguous.
- Use the requested marketing version, not the build number or a test target's version. If omitted, use the app version established in the current release context; otherwise resolve the native app target's version from its project/build settings. Resolve conflicting evidence before writing.
- Select the build the user named or the one identified by the verified upload result. Check that it belongs to the intended app and marketing version and is available for App Store review. Upload acceptance alone does not establish completed processing. If several builds remain plausible, ask which to use rather than selecting an unrelated higher number.
- Inspect the matching version and its submissions before creating anything. A matching submission already waiting for review or in review satisfies a submit request: return its existing status and link. Reuse an existing editable version or draft. For an already approved/released version, report that state rather than creating a duplicate or claiming a new submission. A rejected or cancelled submission needs its actual issues and the user's requested corrections considered before resubmission; do not withdraw a live review to make a new draft.

Prefer an available authenticated App Store Connect connector or supported CLI with the required version/submission operations. Otherwise use the host's browser automation on the authenticated App Store Connect site. A binary uploader and subscription-product submission tools do not submit an app version. Use the actual current UI/API and permissions; no fixed tab IDs, element indexes, app IDs, or credentials belong in this skill.

## Prepare the app version

1. Open the confirmed app's Distribution area and the exact iOS version. If absent, create that version using the platform's new-version action. Preserve an existing editable version instead of starting another one.
2. Carry forward the approved descriptions, screenshots, support/marketing/privacy URLs, keywords, review contact, sign-in requirements, and review notes where they remain accurate. Do not re-enter private contact or demo credentials in chat. Update only fields needed for this release or explicitly requested by the user.
3. Use the release's approved local metadata files or user-provided copy for each existing/requested locale. Inherited **What's New** often still describes the previous release: replace it with changes for the version being submitted. If copy needs preparing, use only the metadata workflow in [publish-app-release, Step 2](../publish-app-release/SKILL.md#step-2--prepare-app-store-metadata); do not start its versioning or publication stages. Preserve real line breaks and one `•` item per line. Save and read back each changed locale, including when switching locales.
4. Attach the exact processed build in the version's Build section and save. Verify both the marketing version and build number in the attached row. Preserve unrelated settings such as the summary rating and phased rollout.
5. Keep an existing release policy. For a newly created version with no established policy or user selection, use manual release. Do not enable automatic public release merely to submit an app for review; report the selected policy.
6. Resolve actual submission validation errors from verified app facts or approved answers. Do not invent privacy, encryption/export-compliance, content-rights, accessibility, age-rating, or sign-in answers. Ask for a genuinely missing required fact after completing the other authorized preparation. Optional assets or notices are not blockers unless Apple requires them for this submission.

## Create and send the submission

Apple's [Submit an app](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-an-app/) guide distinguishes the editable version, a draft submission, and the final submission. Consult the current guide when the interface or available API differs.

1. Use **Add for Review** on the saved version. Reuse a suitable existing draft or create one for the intended version. Inspect all its items: include only the app version and other items the user authorized. For a mixed draft, use a supported move/remove-from-draft flow for only the authorized app item, keeping its version/build and the other items intact, then create its separate draft. If that move is unavailable or ambiguous, retain the draft and resolve the scope before sending; do not delete unrelated items or submit them without authorization.
2. **Ready for Review** means the version has been added to a draft; it has not yet been sent. Open that draft from **Draft Submissions** or **App Review** and confirm the app version and build in its item list.
3. For a submit request, perform **Submit for Review**. For an explicit draft-only request, stop before this action and report the draft accurately.
4. Verify the resulting submission details or authoritative API result. **Waiting for Review** confirms entry into the review queue; **In Review** confirms review has started. A submitted-items confirmation establishes acceptance, but is not approval. Return the actual observed status, without promising approval or a review deadline.

If the final action times out or its outcome is uncertain, read the current submission state before trying again. Reconcile a submission already sent; do not click repeatedly, create another draft, cancel a submission, or change builds to bypass an unclear result. For a processing build, unavailable login, insufficient role, or unresolved validation error, retain completed preparation and report the exact blocker and current state. Never claim success from a click alone.

## Return the result

Report the app/version, selected build, observed review status, submission ID and direct link when available, and whether release after approval is manual or automatic. For a draft or blocked request, say what remains. Keep the final submission page available through the host's deliverable mechanism when supported.

If the release already has a local summary artifact, it may be updated with the observed build processing and App Review submission details. Preserve the signed archive, binary-upload receipt, and published Git objects; submission does not require rebuilding or repeating completed release checks.
