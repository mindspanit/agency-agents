# PRD: TradeBridge External Resources

**Status**: Ready for implementation  
**Product**: Mindspan — TradeBridge (Import / Export)  
**Captured**: 2026-07-22  
**Source**: Product note — implement today  
**Author**: Captured from stakeholder request  

---

## 1. Problem Statement

Trade users working import/export flows in TradeBridge need quick access to important reference material (official sites, Instagram/video explainers, partner docs, compliance links). Today that information lives outside the platform — in chats, bookmarks, or scattered files — so people lose time hunting for it and risk using outdated links.

**Opportunity:** Let teams attach and open external resources (website URLs, Instagram video links, and similar) directly inside TradeBridge import/export, so critical info and documents stay one click away within Mindspan.

---

## 2. Goals & Success Metrics

| Goal | Metric | Target |
|------|--------|--------|
| Keep key trade references inside the workflow | Resources attached per active import/export deal or shipment | ≥1 resource on active deals after adoption |
| Reduce “where’s that link?” friction | Time-to-open a saved resource from TradeBridge | <2 clicks from the deal/shipment view |
| Improve info reliability | Share of opened resources that are still valid (non-404 / reachable) | Track & improve over time |

---

## 3. Non-Goals (v1)

- Full document management / file storage (uploads can be a later phase; v1 is **links/resources**)
- In-app Instagram or video playback hosting (open/embed external content; do not re-host media)
- Public sharing of resource libraries outside Mindspan auth
- AI summarization of linked pages/videos (nice-to-have later)

---

## 4. User Stories

**Primary persona:** Import/export ops user (trader, coordinator, or compliance) using TradeBridge daily.

**Story 1:** As a TradeBridge user, I want to **add a website URL or Instagram/video link** to an import/export record so that my team can open important info without leaving the deal context.

**Acceptance criteria:**
- [ ] User can add a resource with at least: title, URL, optional notes/type
- [ ] Supported examples include website URLs and Instagram (and similar) video links
- [ ] Invalid/empty URLs are rejected with a clear error
- [ ] Resource appears on the related import/export record immediately after save

**Story 2:** As a TradeBridge user, I want to **browse and open saved resources** on an import/export record so that important docs and references are easy to access inside Mindspan.

**Acceptance criteria:**
- [ ] Resources list is visible on the import/export detail view
- [ ] Clicking a resource opens the link (new tab) or shows a safe in-app preview when feasible
- [ ] User can edit title/notes and remove a resource they own (or have permission to manage)

**Story 3:** As a teammate on the same deal, I want to **see resources others added** so the whole team shares one source of truth.

**Acceptance criteria:**
- [ ] Resources are scoped to the import/export entity and visible to authorized team members
- [ ] List shows who added the resource and when (audit-friendly)

---

## 5. Solution Overview

Add an **External Resources** capability to TradeBridge import/export:

1. **Attach** — “Add resource” on import/export detail: paste URL, optional title (auto-suggest from URL/domain when possible), optional type (Website, Instagram/Video, Document link, Other), optional notes.
2. **Access** — Resources panel/section listing title, type icon, domain, and open action.
3. **Manage** — Edit metadata, delete, optionally pin/favorite high-priority links.

**Resource types to support in v1:**
- Website URLs
- Instagram video / reel / post links
- Generic video links (e.g. YouTube) if same URL field works
- External document links (Drive, Dropbox, published PDFs)

**Key design decisions:**
- Store **links + metadata**, not binary files, in v1 — fastest path to “info inside the platform.”
- Prefer open-in-new-tab for third-party hosts; optional lightweight embed later for allowlisted providers.
- Keep the feature **tied to TradeBridge import/export records** first (not a global link dump).

---

## 6. Technical Considerations

**Data model (suggested):**
- `id`, `tradebridge_entity_id` (import/export record), `title`, `url`, `resource_type`, `notes`, `created_by`, `created_at`, `updated_at`
- Index by entity id for list queries
- Validate URL scheme (`https` preferred; block dangerous schemes)

**Security / trust:**
- Open external links with `rel="noopener noreferrer"`
- Consider domain allowlist/blocklist and phishing warnings for unknown domains
- Respect existing TradeBridge authZ (only members of the deal/org can read/write)

**Open questions (resolve during implementation):**
- [ ] Exact parent entity: shipment, deal, consignment, or all import/export record types?
- [ ] Org-level reusable resource library vs. per-record only in v1?
- [ ] Need link preview (og:title / thumbnail) in v1 or title-only?
- [ ] Instagram embed constraints vs. simple external open?

---

## 7. Implementation Checklist (today)

- [ ] Confirm which TradeBridge import/export screens get the Resources section
- [ ] Add API + persistence for create / list / update / delete resources
- [ ] Wire UI: add form, list, open, edit, delete
- [ ] Validate URL types (website + Instagram/video + generic https links)
- [ ] Permissions aligned with existing TradeBridge record access
- [ ] Smoke-test on desktop and mobile web
- [ ] Ship behind feature flag if TradeBridge already uses flags

---

## 8. Original Stakeholder Note

> For import/export TradeBridge functionality, we need a new feature to add resources like website URLs, Instagram video links, etc. which will be easier to access important info and document within our platform.
