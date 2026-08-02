# Terms Analysis Browser Extension Feasibility Study

## Executive summary

A browser-based product that detects signup or terms-acceptance moments, extracts the applicable Terms of Service or related policies, and presents user-facing risk summaries is feasible as an MVP, but only if the product is explicit about coverage limits and avoids presenting automated analysis as legal advice. The strongest near-term product path is a Chrome extension that performs local page detection and content extraction, asks for explicit user consent before sending extracted terms to an analysis backend, and returns cited, confidence-scored findings in a non-blocking UI.

The product should not promise universal interception of every acceptance action. Arbitrary websites use different markup, single-page application frameworks, modals, embedded iframes, PDFs, Shadow DOM, custom elements, and dynamically generated flows. Reliable coverage is achievable for common patterns, but long-tail detection and extraction should be treated as best effort with visible confidence levels and manual user-triggered fallbacks.

The recommended MVP is documentation- and citation-first: capture the source text, URL, version/date metadata when available, content hash, and source spans for each finding. Deterministic clause and risk extraction should run before LLM synthesis. The LLM should explain and summarize already-grounded findings, not invent conclusions from a generic prompt.

## Feasibility conclusion

**Go, with constraints.** The product is technically feasible for a useful MVP if it focuses on common signup and acceptance patterns, provides clear confidence states, and gives users inspectable evidence for every risk flag. It is not feasible to silently and perfectly detect every legal acceptance event across the web in the first release.

### Feasible in MVP

- Detecting many signup, checkout, subscription, and account-creation pages with content-script DOM heuristics.
- Identifying common acceptance controls such as checkboxes, buttons, labels, nearby terms links, and modal dialogs.
- Extracting terms from linked HTML pages, same-origin modal content, and accessible document text.
- Producing clause-level summaries with source citations and confidence levels.
- Providing a browser badge, hover/quick summary, side panel, and detailed report page.
- Supporting explicit user consent before backend analysis.

### Not reliable enough to promise in MVP

- Silent universal interception of all acceptance actions.
- Complete extraction from every iframe, authenticated page, PDF, or dynamically rendered policy.
- Jurisdiction-specific legal conclusions without review by qualified counsel.
- Definitive risk scoring that users can treat as legal advice.
- Accurate analysis where the source terms are incomplete, inaccessible, stale, or contradicted by linked policies.

## Recommended MVP

Build a Chrome extension with local detection and extraction, optional backend AI analysis, and a report web app for detailed review.

MVP capabilities:

1. **Page detection**: content scripts detect likely signup, subscription, checkout, account-creation, and terms-acceptance UI.
2. **Terms discovery**: collect linked Terms of Service, Terms and Conditions, Privacy Policy, subscription, cancellation, refund, arbitration, and acceptable-use documents from the visible page context.
3. **Source capture**: store URL, page title, detected flow type, extraction timestamp, content hash, visible link text, nearby acceptance copy, and source text snippets.
4. **Analysis pipeline**: run deterministic clause/risk extraction first, then LLM synthesis with retrieval-grounded source spans.
5. **User-facing UX**: show a non-blocking badge or hover summary for quick risk awareness, plus a side panel or web report for citations, assumptions, and stress-test results.
6. **Privacy controls**: require explicit consent before sending terms text to a backend; avoid collecting account credentials, payment data, or unrelated page content; default to short retention and user deletion controls.
7. **Failure handling**: show low-confidence prompts and manual paste/upload options when detection or extraction is incomplete.

## Recommended architecture

```mermaid
flowchart TD
    A["Content script detects signup or acceptance UI"] --> B{"Terms link or modal found?"}
    B -->|"Yes"| C["Extractor captures terms text and metadata"]
    B -->|"No"| D["Heuristic scanner looks for nearby policy links"]
    D --> E{"Enough content found?"}
    E -->|"No"| F["Show low-confidence prompt"]
    E -->|"Yes"| C
    C --> G{"Analysis mode"}
    G -->|"Local MVP fallback"| H["On-device rules and lightweight classifiers"]
    G -->|"Backend AI recommended MVP"| I["Backend analysis service"]
    H --> J["Risk model produces summary and flags"]
    I --> J
    J --> K["Hover summary renders non-intrusive risks"]
    J --> L["Detailed web report renders citations and stress tests"]
    L --> M["User reviews risks before accepting terms"]
```

### Components

- **Chrome extension content scripts**: observe DOM changes, inspect visible controls and links, extract accessible text, and annotate likely terms-related UI.
- **Extension service worker**: orchestrates extraction, user consent, caching, backend calls, notification state, and report creation.
- **Local rules engine**: performs lightweight pattern matching for known clauses and high-confidence warning categories.
- **Backend analysis API**: handles heavier document parsing, embeddings, retrieval, LLM extraction, LLM synthesis, report generation, and model evaluation logging.
- **Report web app**: renders detailed findings, source citations, assumptions, confidence levels, snapshots, and export/share controls.
- **Storage layer**: stores minimal metadata locally by default; stores backend reports only when the user consents and with clear retention limits.

## Architecture options compared

| Option | Strengths | Weaknesses | Privacy posture | Reliability posture | Recommendation |
| --- | --- | --- | --- | --- | --- |
| Local-only analysis | Strongest privacy story; lower backend cost; works without accounts; less regulatory exposure from storing documents | Limited model capacity in extension; harder to run robust OCR/PDF parsing/LLM reasoning; browser resource limits; slower iteration on models | Best if no text leaves device | Good for detection and simple rules; weaker for nuanced legal summaries | Keep as fallback and privacy-first mode, not the only MVP path |
| Hybrid local extraction + backend AI | Balances privacy, capability, and cost; local code minimizes page data sent; backend can run stronger models and evaluations | Requires consent UX, backend security, retention policy, and trust-building; still has latency and cost | Good if content is minimized, consented, encrypted, and deletable | Best MVP balance: local detection plus scalable analysis | Recommended MVP architecture |
| Backend-heavy analysis | Centralized control; easiest to run large models and store reports; simplest extension logic | Highest privacy risk; may collect browsing context; stronger security/compliance obligations; trust barrier for users | Weakest unless aggressively minimized and consented | Strong analysis once text arrives, but detection still depends on extension | Avoid for MVP except for explicitly submitted report generation |

## Detection methods for signup and terms acceptance

Detection should combine multiple weak signals rather than depend on a single selector. Every detection should produce a confidence score and explanation such as: "Terms link found near signup button" or "Checkbox label references agreement."

### DOM heuristics

- Inspect forms, buttons, links, labels, checkboxes, radio controls, and submit inputs.
- Look for text patterns such as "Sign up", "Create account", "Subscribe", "Start trial", "Checkout", "Place order", "Join", "Continue", "I agree", "Accept", "Terms", "Terms of Service", "Terms and Conditions", "Privacy Policy", "User Agreement", and "By continuing".
- Evaluate visual and DOM proximity between acceptance controls and policy links.
- Prefer visible, user-interactable elements over hidden template text.
- Track disabled submit buttons that become enabled after a terms checkbox is selected.

### Semantic button/link text

Common acceptance flows use natural-language consent copy near the call to action:

- "By clicking Create Account, you agree to..."
- "I have read and agree to the Terms..."
- "Continue means you accept..."
- "Start free trial; cancel anytime..."

The detector should parse nearby text nodes, accessible names, `aria-label`, `aria-describedby`, and labels associated with form controls.

### Checkbox patterns

Checkboxes are high-value signals when they are near legal links or agreement language. The detector should inspect:

- `label[for]` associations and wrapping labels.
- Text within adjacent siblings or parent containers.
- Required checkboxes in signup or checkout forms.
- Pre-checked boxes, which may warrant a stronger UX warning.

### Mutation observers for SPAs

Single-page applications often render flows after client-side route changes. The extension should use debounced `MutationObserver` logic to rescan when substantial DOM changes occur. It should avoid excessive CPU usage by limiting scan frequency, scanning visible regions first, and caching already-analyzed nodes.

### Form-submit observation limits

The extension can observe click and submit events in the page context, but it should not rely on intercepting or blocking submission as the primary design. Browser security boundaries, synthetic events, shadow roots, framework handlers, cross-origin iframes, and user expectations make universal interception unreliable and risky. The MVP should notify before acceptance when confidence is high and provide a visible manual trigger otherwise.

### Shadow DOM and iframe limitations

- Open Shadow DOM can often be inspected; closed Shadow DOM generally cannot.
- Cross-origin iframes are restricted by browser security policy.
- Payment, identity, and embedded signup providers may render critical controls inside inaccessible frames.
- The product should explain when it cannot inspect embedded content and allow manual link/paste analysis.

### Accessibility-tree signals

Accessible names and relationships can improve detection where visual text is not obvious in raw DOM. The extension should use available DOM accessibility attributes, including `aria-label`, `aria-labelledby`, `aria-describedby`, roles, and label relationships. It should not assume that all accessibility-tree information is directly available to a content script, but it can use author-provided ARIA and semantic HTML as additional signals.

### Site-specific rules

A small rule registry may be useful for high-traffic sites or frameworks, but it should not become the core strategy. Site-specific rules are brittle, require maintenance, and can create uneven coverage. They are best used as fallbacks or confidence boosters.

### Detection confidence scoring

Recommended scoring inputs:

- Legal keyword match strength.
- Proximity between acceptance action and legal link.
- Presence of required checkbox or agreement phrase.
- Flow context such as signup, checkout, trial, subscription, or account creation.
- Visibility and interactability of elements.
- Whether source terms were extracted successfully.
- Whether the page uses inaccessible frames or closed components.

Suggested states:

- **High confidence**: acceptance action, agreement copy, and terms link are all found near each other.
- **Medium confidence**: signup/checkout action and policy link are found, but relationship is indirect.
- **Low confidence**: page may involve account creation or purchase, but terms source is missing or ambiguous.
- **Unavailable**: extraction is blocked by access controls, cross-origin frames, or document type limitations.

## Terms extraction

Extraction should preserve evidence. The product is only as trustworthy as the source text behind its findings.

### Direct linked terms pages

For visible links to terms or policies, the extension should capture:

- Canonical URL and resolved final URL after redirects.
- Link text and surrounding page text.
- Retrieval timestamp.
- HTTP status and content type when available through extension/background fetch.
- Page title and detected language.
- Main text extraction output.
- Content hash for snapshot comparison.

### Modal content

Some sites show terms in modals rather than separate pages. The extension should extract visible modal text when accessible and record the DOM context that triggered it. Modal extraction should distinguish between complete terms and short consent summaries.

### Embedded iframes

Same-origin iframes may be extractable. Cross-origin iframes generally are not available to content scripts without host permissions and browser policy constraints. The UX should surface this as a confidence limitation rather than silently pretending the analysis is complete.

### PDF and HTML extraction

HTML extraction should prioritize main legal text and remove navigation, cookie banners, footers, ads, and unrelated boilerplate. PDF extraction may require backend processing for robust text extraction, page references, and OCR fallback. The MVP can support text-based PDFs first and mark scanned PDFs as unsupported or low confidence until OCR is added.

### Boilerplate removal

Boilerplate removal should use a conservative approach:

- Keep headings, numbered sections, definitions, and tables.
- Remove repeated navigation, headers, footers, newsletter prompts, cookie banners, and unrelated page chrome.
- Preserve section ordering and enough context for citations.
- Avoid aggressive summarization before legal-risk extraction.

### Language detection

The system should detect document language before analysis. For non-English terms, the MVP should either use a tested multilingual pipeline or clearly mark the analysis as lower confidence. Translation introduces legal nuance risk and should preserve original text citations.

### Version, date, and canonical capture

Terms change frequently. Capture:

- Effective date.
- Last updated date.
- Version number if present.
- Canonical URL.
- Retrieval timestamp.
- Content hash.
- Prior snapshot hash if available.

### Failure handling

When extraction fails or appears incomplete, the product should:

- Display a low-confidence state.
- Explain what could not be accessed.
- Offer manual paste/upload/link entry.
- Avoid producing definitive risk conclusions.
- Allow the user to continue without interruption.

## NLP and AI analysis techniques

The analysis pipeline should combine deterministic extraction, retrieval, and constrained synthesis.

### Rule-based legal pattern matching

Rules can reliably catch many high-risk or high-interest clauses:

- Arbitration and class-action waiver.
- Auto-renewal and cancellation terms.
- Refund limitations.
- Unilateral modification rights.
- Data sale/sharing language.
- Content license grants.
- Account termination discretion.
- Liability limitation and warranty disclaimer.
- Governing law and venue.
- Age restrictions.

Rules are interpretable and cheap, but they miss paraphrases and can over-trigger on unrelated text.

### Embedding retrieval

Embeddings help map user-facing risk categories to semantically similar source clauses. Retrieval should return source spans, not just document-level matches. Embeddings are useful for finding paraphrased clauses, but they need careful chunking and evaluation to avoid missing cross-section dependencies.

### Clause classification models

A clause classifier can label chunks by category and confidence. This can be a traditional model, small transformer, or LLM-based classifier. The MVP can start with rules plus LLM classification and later replace high-volume paths with tuned smaller models.

### LLM extraction

LLMs are useful for structured extraction when prompts require JSON-like findings with source quotes, confidence, and uncertainty. Prompts should instruct the model to state when evidence is missing and to avoid jurisdiction-specific legal conclusions unless explicitly supported.

### Retrieval-augmented generation

RAG should be used for synthesis: retrieve relevant clauses, then generate a user-readable explanation grounded in those clauses. The report should always show source quotes and section references when possible.

### Legal-domain fine-tuning

Fine-tuning may improve consistency after the product has a labeled dataset of clauses, outcomes, false positives, and user feedback. It should not be the first milestone. Before fine-tuning, the team needs evaluation data and clear target behaviors.

### Evaluation datasets

Build an internal evaluation set containing:

- Public terms from common consumer services.
- Known examples of arbitration, class-action waiver, auto-renewal, data sharing, broad content license, unilateral change, and refund restriction clauses.
- Difficult cases with nested references, contradictory sections, policy cross-links, and old/new versions.
- Multilingual and translated terms.
- Documents with extraction noise.
- Negative examples where keywords appear but no actual risk clause exists.

## Recommended analysis pipeline

1. Extract document text and metadata.
2. Segment by headings, sections, paragraphs, tables, and lists.
3. Run language detection and document quality checks.
4. Run deterministic rules for high-confidence clause discovery.
5. Run embeddings to retrieve semantically relevant chunks for each risk category.
6. Run clause classification with confidence scores.
7. Run contradiction and missing-clause checks.
8. Run LLM synthesis only over retrieved and classified evidence.
9. Generate a report with citations, assumptions, confidence levels, and user-facing caveats.
10. Store minimal report metadata and source snapshot according to user retention preferences.

## Privacy and security analysis

Terms pages can include browsing context, company names, account context, plan details, geographic hints, and occasionally personal information embedded in authenticated pages. The extension must treat extracted page data as sensitive.

### Local-only processing

Benefits:

- Maximum user trust and minimal server-side data exposure.
- Lower compliance burden around retention and breach risk.
- No backend inference cost.

Risks:

- Weaker analysis quality for long and complex documents.
- Browser performance and memory constraints.
- Harder to update and evaluate models quickly.
- Limited PDF/OCR support.

### Backend-only processing

Benefits:

- Centralized models, logging, report generation, and quality improvement.
- Easier to run large LLMs, OCR, embeddings, and batch analysis.

Risks:

- Highest privacy trust barrier.
- Potential collection of browsing history and sensitive page context.
- Stronger compliance obligations for retention, access control, audit logging, regional processing, and deletion.
- Higher reputational risk if users believe the extension watches every signup.

### Hybrid processing

Benefits:

- Local extension filters and minimizes what is sent.
- Backend handles heavier AI tasks only after consent.
- Users can choose local fallback or detailed report mode.
- Better balance of quality, trust, cost, and iteration speed.

Risks:

- Consent UX must be clear and not manipulative.
- Requires careful source minimization and redaction.
- Still needs backend security, retention, and deletion controls.

### Privacy recommendations

- Ask for explicit consent before sending extracted terms text to a backend.
- Do not send unrelated page DOM, credentials, payment fields, cookies, or form values.
- Avoid account creation for basic analysis.
- Use encryption in transit and at rest for backend-stored reports.
- Default to short retention for raw extracted text.
- Offer immediate deletion of reports and snapshots.
- Separate telemetry from document content.
- Aggregate only minimal product analytics necessary to improve detection and reliability.
- Provide a privacy mode that performs only local rules-based analysis.
- Document regional processing and retention commitments.

### Threat model considerations

- Malicious pages attempting to trigger excessive scans or leak user data through crafted terms content.
- Prompt injection inside legal text attempting to influence LLM output.
- Backend compromise exposing submitted terms and browsing metadata.
- Extension permission overreach reducing store approval odds and user trust.
- Cross-site scripting or unsafe rendering in report pages.
- Model logs retaining sensitive submitted text.

Mitigations include strict content minimization, prompt-injection-resistant analysis design, output escaping, no execution of extracted content, scoped permissions, secure backend isolation, audit logs for administrative access, and retention limits.

## Stress testing and risk identification

Stress testing should measure both extraction reliability and analysis quality.

### Adversarial review prompts

Use internal red-team prompts and documents to test whether the system:

- Refuses to make unsupported legal conclusions.
- Preserves citations and does not cite irrelevant spans.
- Identifies uncertainty when terms are incomplete.
- Resists prompt injection embedded in legal text.
- Avoids treating marketing copy as binding terms.
- Handles contradictory clauses without hiding the conflict.

### Clause-level risk taxonomy

| Category | Example signals | User-facing explanation |
| --- | --- | --- |
| Arbitration/class-action waiver | Mandatory arbitration, jury waiver, class waiver | Limits how disputes can be brought or combined with other users. |
| Auto-renewal/cancellation | Automatic billing, cancellation window, trial conversion | May make it harder to stop future charges. |
| Refund limits | No refunds, credits only, discretionary refunds | Limits recovery after cancellation or dissatisfaction. |
| Data sharing/sale | Sell, share, partners, advertising, third parties | May allow broader use or transfer of personal data. |
| Content license | Perpetual, irrevocable, sublicensable, worldwide license | May grant broad rights to user-generated content. |
| Unilateral changes | Change terms at any time, continued use acceptance | Allows terms to change after signup. |
| Account termination | Suspend or terminate at sole discretion | May limit access or recourse if account is closed. |
| Liability limits | Cap on damages, disclaimers, no warranty | Reduces remedies if the service fails or causes harm. |
| Governing law/venue | Required jurisdiction or forum | May require disputes in a distant or unfavorable location. |
| Missing or unclear terms | No cancellation terms, no effective date, broken links | Important obligations may be unavailable or ambiguous. |

### Scoring rubric

Scores should be framed as product risk indicators, not legal determinations.

- **Severity**: potential user impact if the clause applies.
- **Confidence**: strength and clarity of source evidence.
- **Applicability**: whether the clause likely applies to the detected action, user type, and service flow.
- **Actionability**: whether the user can do something practical before accepting.
- **Novelty**: whether the clause is unusually broad compared with common consumer expectations.

Example labels:

- **High attention**: strong evidence of a clause that materially affects rights, payments, data, or content.
- **Review recommended**: plausible risk but context or applicability is uncertain.
- **Informational**: common clause or low-impact issue.
- **Unknown**: insufficient source material.

### Jurisdiction-sensitive assumptions

The product should avoid stating that a clause is enforceable or illegal in a particular jurisdiction unless supported by reviewed legal content and counsel-approved rules. Instead, it can say that a clause "may affect dispute rights" or "may require review under local law."

### User profiles

The report should distinguish when possible between:

- Consumer users.
- Small business customers.
- Enterprise buyers.
- Creators uploading content.
- Parents or minors.
- Regulated professionals.

Risk relevance changes by profile. For example, broad content licenses matter more to creators, while auto-renewal and refund rules matter more for subscription buyers.

### Contradiction and missing-clause checks

Useful checks include:

- Cancellation advertised on signup page but absent or different in terms.
- Trial advertised as free but converts automatically with limited notice.
- Privacy policy references data categories not mentioned in signup copy.
- Terms refer to separate policies that were not extracted.
- Effective date missing or older than a linked policy date.

## Competitor landscape

This landscape is representative rather than exhaustive. Competitor details can change quickly and should be revalidated before fundraising, launch positioning, or legal claims.

| Category / representative products | What they do well | Gaps and differentiation opportunity |
| --- | --- | --- |
| ToS;DR-style terms ratings | Consumer-friendly summaries and ratings for popular services; community-readable risk categories | Often limited to covered services; may not detect acceptance moments; source freshness can vary |
| Polisis/Pribot-style privacy policy analysis | Structured privacy policy interpretation and user Q&A; strong focus on privacy practices | Typically privacy-policy-focused rather than full terms acceptance; may not cover subscription, arbitration, content license, or cancellation risk |
| Browser privacy extensions | Strong browser integration and real-time context; user trust around privacy warnings | Usually focus on trackers, cookies, ads, or permissions rather than legal terms analysis |
| Contract-review AI products | Deeper clause extraction, negotiation support, enterprise workflows, playbooks | Often aimed at businesses/legal teams, not consumer signup flows; may require document upload outside the acceptance context |
| General LLM summarizers | Flexible summaries for pasted terms; easy to prototype | Weak detection automation, inconsistent citations, privacy uncertainty, hallucination risk |
| Compliance/legal-tech platforms | Mature controls, audit trails, policy management, jurisdiction workflows | Usually sell to companies managing compliance, not end users deciding whether to accept terms |

### Comparison dimensions

The product can differentiate by combining:

- Acceptance-time detection.
- Source-cited risk flags.
- Privacy-preserving local extraction.
- Consumer-readable summaries.
- Detailed report pages for users who want evidence.
- Historical snapshots showing how terms changed over time.

The strongest positioning is not "an AI lawyer in your browser." It is "a risk-aware reading assistant that surfaces important clauses before you accept."

## UX delivery options

### Hover summaries

Pros:

- Low friction.
- Keeps users in context.
- Useful for quick awareness near the acceptance UI.

Cons:

- Limited space for nuance and citations.
- Easy to ignore or overcompress.
- Can conflict with page layout.

### Inline badges

Pros:

- Persistent but non-blocking.
- Can show confidence and risk count.
- Good entry point to side panel.

Cons:

- Requires careful visual design to avoid feeling like an ad or scareware.
- May be hard to position reliably across sites.

### Side panels

Pros:

- Good balance of context and detail.
- Allows citations, assumptions, and expanded explanations.
- Native browser side panel patterns are familiar to many users.

Cons:

- More implementation complexity.
- Users may miss it if it does not open at the right time.

### Acceptance-time warnings

Pros:

- Highest chance of influencing the decision before acceptance.
- Useful for high-confidence, high-attention risks.

Cons:

- Can become annoying or habituating.
- Blocking flows may feel intrusive and increase uninstall risk.
- False positives are especially damaging.

### Notification-style prompts

Pros:

- Easy to implement and visible.
- Works when inline placement is difficult.

Cons:

- Browser notifications may be ignored or disabled.
- Feels detached from the legal text.

### Independent web reports

Pros:

- Best format for detailed citations, stress-test results, snapshots, and sharing.
- Useful for later review and product-led retention.

Cons:

- Requires storage, auth decisions, deletion controls, and stronger privacy messaging.
- Takes users away from the acceptance moment if overused.

### UX recommendation

Use a layered UX:

1. **Non-blocking page badge or hover** for quick awareness.
2. **Side panel** for concise findings and source snippets.
3. **Detailed web report** for citations, assumptions, stress-test results, and historical snapshots.
4. **High-attention warning** only when confidence and severity are both high.
5. **Manual analyze button** for low-confidence pages or unsupported flows.

## Suggested technology stack

This is a feasibility recommendation, not a commitment to a scaffolded implementation. The stack should be validated during prototype work, but a practical MVP stack would be:

- **Extension**: Chrome Manifest V3 extension, TypeScript, content scripts, a background service worker, `activeTab` or narrowly scoped host permissions where practical, and the browser side panel API for detailed findings.
- **Extraction**: DOM text extraction in the content script, background fetch for linked public terms where permissions allow, conservative readability-style HTML cleanup, and backend PDF parsing for text PDFs.
- **Backend API**: HTTPS JSON API for submitted terms, document segmentation, embeddings, clause classification, LLM synthesis, report generation, and deletion requests.
- **AI layer**: deterministic rules and regexes for high-confidence clauses, embedding retrieval over document chunks, LLM structured extraction with cited spans, and model routing to control cost and latency.
- **Report app**: web report renderer that treats extracted content as untrusted text, escapes all source snippets, shows assumptions and citations, and supports user deletion.
- **Storage**: local extension storage for minimal metadata and user preferences; backend object/database storage only for consented reports with short default retention.
- **Observability**: privacy-preserving metrics for detector confidence, extraction failures, latency, and user-reported false positives/negatives; no raw terms text in routine analytics.

## MVP roadmap

### MVP phase

- Chrome extension with content-script detection for common signup, checkout, subscription, and account creation flows.
- Terms link discovery and HTML/modal extraction.
- Manual paste/link fallback.
- Local rules for key risk categories.
- Backend analysis API for LLM-assisted cited summaries after explicit consent.
- Side panel and report page.
- Confidence levels, disclaimers, and source citations.
- Minimal local storage and short backend retention.

### Beta hardening

- Improved PDF text extraction.
- Better SPA scanning and performance throttling.
- Expanded clause taxonomy and evaluation dataset.
- Snapshot comparison for changed terms.
- User feedback loop for false positives and missed risks.
- More robust multilingual handling.
- Security review of extension permissions, backend storage, and report rendering.
- Site-specific rules for high-traffic services where generic detection underperforms.

### Later advanced capabilities

- Local small-model classification for privacy-first users.
- OCR for scanned PDFs and images.
- Personalized risk preferences by user profile.
- Organization/team report sharing.
- Jurisdiction-aware counsel-reviewed playbooks.
- Negotiation or alternative-service recommendations.
- Continuous monitoring of accepted terms for changes.

## Legal and product boundaries

The product should include clear boundaries:

- It is not a law firm and does not provide legal advice.
- Findings are automated risk indicators based on extracted source text.
- Users should review the cited clauses themselves.
- Important decisions should be reviewed with qualified counsel.
- Confidence levels reflect extraction and analysis quality, not enforceability.

Language should be conservative. Prefer "This clause may limit your ability to join a class action" over "This clause is illegal" or "You cannot sue."

## Major risks and mitigations

| Risk | Impact | Mitigation |
| --- | --- | --- |
| Detection false positives | Annoying warnings and reduced trust | Confidence scoring, non-blocking UX, user feedback, conservative high-attention alerts |
| Detection false negatives | Missed acceptance moments | Manual analyze button, browser badge, recurring scans, user education about coverage limits |
| Incomplete extraction | Misleading or partial analysis | Source quality checks, low-confidence states, manual paste/upload, citations, document completeness checks |
| Hallucinated legal conclusions | User harm, reputational damage, regulatory concern | RAG over source spans, structured extraction, conservative prompts, evaluation set, disclaimers, counsel review for templates |
| Privacy trust barrier | Low adoption or store rejection | Local detection, explicit consent, content minimization, no account required for basic use, deletion controls |
| Model cost and latency | Poor UX or unsustainable unit economics | Cache public terms hashes, tiered analysis, local rules first, asynchronous report generation, model routing |
| Competitor differentiation | Product seen as generic summarizer | Focus on acceptance-time detection, citations, privacy controls, snapshots, and risk taxonomy |
| Regulatory concerns around legal advice | Legal exposure and platform risk | Clear product boundary, conservative language, counsel-reviewed disclaimers, avoid enforceability claims |
| User habituation to warnings | Users ignore alerts | Alert only on high-confidence/high-severity issues, summarize changes, allow preference tuning |
| Prompt injection in terms text | Corrupted analysis output | Treat source text as untrusted data, isolate instructions from evidence, schema validation, citation verification |
| Extension permission overreach | Lower install conversion and review risk | Request narrow host permissions, explain permissions, use activeTab where practical, progressive permission prompts |
| Security bugs in report rendering | XSS or data leakage | Escape extracted content, sanitize HTML, render text not raw HTML, security testing, CSP |

## Implementation assumptions

- The first platform is Chrome or Chromium-based browsers because extension APIs, side panels, and market reach make MVP iteration practical.
- The product analyzes public or user-accessible terms submitted by the user, not private account data.
- The backend only receives extracted terms text and minimal metadata after consent.
- The MVP focuses on English-language consumer and prosumer terms first unless multilingual support is explicitly prioritized.
- Legal templates, disclaimers, and risk language should be reviewed by counsel before launch.

## Final recommendation

Proceed with a hybrid MVP: local extension detection and extraction, explicit user consent for backend AI analysis, and source-cited reports with confidence levels. Do not start by building a backend-heavy summarizer or by promising universal acceptance interception. The core product value is reliable enough in-context risk awareness with visible evidence and graceful failure modes.

The first implementation milestone should prove three things:

1. The extension can detect common acceptance flows without excessive false positives.
2. The extractor can capture complete, citeable terms text for common HTML and modal cases.
3. The analysis pipeline can produce useful, conservative, source-grounded risk findings that users can inspect before accepting terms.
