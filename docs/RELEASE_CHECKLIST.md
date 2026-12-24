# Release checklist

Treat this as a go/no-go gate for each public release. The repository can verify build and packaging details, but it cannot verify publisher-owned Google, Chrome Web Store, legal, or operational setup. Do not publish until every applicable item is checked.

## Publisher, privacy, and policy

- [ ] Replace the release-blocker placeholders in [PRIVACY.md](../PRIVACY.md) with a monitored contact and the final public HTTPS policy URL.
- [ ] Host the final privacy notice at that URL. Make sure the notice accurately covers local storage, backups, credential protection limits, page access, OCR, Google services, and each AI provider used by the release.
- [ ] Decide and document how users can delete their local data and revoke Google access; confirm the published notice describes the actual behavior.
- [ ] Complete the Chrome Web Store privacy/data-use disclosures and ensure they match the extension behavior and privacy notice.
- [ ] Get qualified advice on privacy, education, and child-directed-service requirements for the intended audience and distribution regions. This checklist is not legal advice.
- [ ] Provide a working support channel and a process to respond to privacy and security reports.

## Identity, OAuth, and permissions

- [ ] Set the release version and final name, description, icons, and minimum Chrome version in both `manifest.json` and `public/manifest.json`.
- [ ] Confirm the production Google OAuth client is publisher-owned, configured for the final Chrome extension ID, and approved for the scopes actually used. Verify the consent screen and any required Google verification.
- [ ] Review every permission and host permission against the release's shipped features. Remove access that is not needed.
- [ ] Decide whether automatic CAPTCHA detection on all sites is essential. If retaining `"<all_urls>"`, explain the user benefit and behavior clearly in the store listing and privacy notice; otherwise, narrow or remove the access and test the affected features.
- [ ] Verify the Chrome Web Store listing, OAuth consent disclosures, and privacy notice all describe the same data flows and permissions.

## Security and data handling

- [ ] Check source files and the production `dist/` output for private API keys, credentials, test data, and development-only configuration. Never ship provider secrets in the extension.
- [ ] Review credential handling with the documented limitation that the local encryption key is also stored in the browser profile; do not describe this as protection from someone with access to that profile.
- [ ] Verify file type/size and archive-entry limits, invalid-file errors, and failure handling for ingestion and OCR.
- [ ] Verify external requests go only to the intended providers, errors do not expose credentials or sensitive content, and user-selected content is sent only as described.
- [ ] Confirm backup export/import and deletion behavior in a clean profile; remind users that exported backups may contain private notebook data.

## Automated checks

Run from the repository root after installing the locked dependencies. Build before production validation because the validator checks `dist/`.

```bash
npm ci
npm run typecheck
npm run lint
npm test
npm run build
npm run validate:production
```

- [ ] All commands pass on the release candidate.
- [ ] Review the production build output and confirm it contains the expected manifest, icons, UI, service worker, and content script.

## Manual release-candidate test

- [ ] Load the built `dist/` folder into a clean Chrome profile and check install, startup, side panel, and update/version behavior.
- [ ] Test notebook editing, subject management, local persistence, export/import, and deletion.
- [ ] Test offline behavior and queued/retried Google Docs sync, then verify Drive search and Google web search with production configuration.
- [ ] Test each supported AI provider, key setup/removal, request failures, and the exact context users choose to send.
- [ ] Test supported PDF/DOCX/text/archive/image ingestion, size-limit errors, OCR, screen capture, and page reading.
- [ ] Test watch and auto web-agent modes and CAPTCHA notifications. Confirm the extension does not solve or bypass CAPTCHA challenges.
- [ ] Check Chrome DevTools and extension errors during the test run; resolve release-blocking errors before submission.

## Store submission and launch

- [ ] Prepare accurate store description, screenshots, support contact, privacy URL, permission justifications, and data-use disclosures.
- [ ] Submit the exact build that passed the checks above; record its version and retain the tested package and source revision for rollback/support.
- [ ] Confirm the published listing and installed store build work after approval, including OAuth and any Google verification requirements.

