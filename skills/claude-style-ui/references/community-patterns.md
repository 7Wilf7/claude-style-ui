# Selected community interface patterns

Read only for the requested feature. Observations below come from the pinned implementations. Apply the interaction guidance independently within the target project.

## Evidence map

| Source and fixed revision | Role / license at that revision | Inspected implementation |
| --- | --- | --- |
| [imsai-sh/open-claude-design](https://github.com/imsai-sh/open-claude-design/tree/19b48b1096f97c96cc21f58b1af9c411da65b46f) | Community reconstruction of `claude.ai/design`; pre-alpha, Apache-2.0 | `packages/design-tokens/src/index.ts`; `apps/web/src/features/chat/ChatMsg.tsx`, `Composer.tsx`; `apps/web/src/routes/Workspace.tsx` |
| [Damienchakma/Open-claude](https://github.com/Damienchakma/Open-claude/tree/9f37bbb8c8819e01481f5615f963d35da52d6cbf) | Claude-inspired chat implementation; MIT | `src/index.css`; `src/components/ThinkingDisplay.jsx`, `ArtifactPanel.jsx` |
| [siteboon/claudecodeui](https://github.com/siteboon/claudecodeui/tree/c17c2f6d5f7e1e1d47fe37144ce0b2030002e331) | CloudCLI agent workbench; adjacent interaction reference, **not a Claude appearance specification**; AGPL-3.0-or-later with additional terms noted in README | `src/modules/chat/transcript/LazyMessageRow.tsx`; `hooks/useChatComposerState.ts`, `hooks/useChatSessionState.ts` under `src/modules/chat/` |
| [CloudCLI mobile composer update](https://github.com/siteboon/claudecodeui/tree/13e9ef64977d909eaf881eb83fec250c679f3d5c) | Same project and license, not independent visual evidence | `src/modules/chat/hooks/useChatComposerState.ts:198–209,1374–1396`; `src/modules/chat/composer/TokenUsageSummary.tsx`; `src/modules/chat/tests/composerSoftKeyboardEnter.test.tsx`, `tokenUsageSummaryFormat.test.tsx` |

The files were inspected statically. No new source applications, dependencies, model calls or native hosts were run. Links pin the evidence; paths are relative to each repository. Consult the actual license and notices before copying implementation. No code or assets from these projects are included in this skill.

## Quiet conversation hierarchy and grouped tools

Open Claude Design's `ChatMsg.tsx:68–155` uses a small filled user block, comparatively plain assistant text and a compact mono frame; `flushTools` at `383–387` groups consecutive tools. The useful lesson is less repeated chrome, not its exact 13.5 px text or 12 px bubble radius. The source targets a design workbench; it does not establish the geometry of classic Claude chat.

When the requested assistant interface shows many operations, group contiguous routine activity with a clear summary and expandable details. Keep a pending decision, actionable failure or cancellation visible at the level where the user needs to act; do not bury it in a collapsed successful group. Let real controller state determine count, progress and outcome. Preserve the user's expansion choice and expose the disclosure with the project's accessible primitive.

In a streaming transcript, [keep expanded tool details in view](advanced-interactions.md#keep-expanded-tool-details-in-view) when opening a card changes the message height.

`ThinkingDisplay.jsx:16–73` in Open-claude illustrates automatic opening during incoming content, bottom-aware following and distinct character/token metrics. The pinned version keeps the panel open when streaming ends. [A later revision](https://github.com/Damienchakma/Open-claude/blob/13200a12e73488dab1eda7db8fd6f9dc6a6d16af/src/components/ThinkingDisplay.jsx) moves the early return after the hooks and auto-collapses on completion. It retains a fixed panel ID. Design any completion compaction to preserve the user’s explicit open choice and focus, and use a distinct ID per disclosure. Display only real operation events and measurements. Keep existing [scroll and disclosure contracts](advanced-interactions.md) authoritative.

## Artifact views should preserve the user's work

Open-claude's `ArtifactPanel.jsx:85–224` separates Preview from Source and adapts a desktop side pane to an overlay on narrow screens. Open Claude Design's `Workspace.tsx:116–123,316–364` keeps the preview mounted while hiding it with `display:none` when another view is selected. That avoids rebuilding the same iframe and losing in-preview state on a simple tab change.

For a requested artifact feature, model artifact identity/version separately from its selected view. Switching Preview/Source for the same trusted instance should retain useful preview state, source selection, unsaved edits and a return path. An explicit artifact revision or reset may deliberately rebuild it. Remove inactive views from keyboard/accessibility navigation; restore focus to a meaningful visible control. Keeping a frame mounted does not mean approving background timers, audio, network traffic or later privileged actions. Pause or dispose those resources according to the feature's lifecycle, and destroy the instance on project/account change.

Keep the target project's iframe isolation and validated host messaging. The source's permissive sandbox and CDN runtime are not a recipe for this skill. The originally pinned Open-claude copy handler reported success early. [The current handler](https://github.com/Damienchakma/Open-claude/blob/13200a12e73488dab1eda7db8fd6f9dc6a6d16af/src/components/ArtifactPanel.jsx) awaits clipboard acceptance and silently catches rejection. Use the actual result and give the user a recovery path when copy fails. A visual preview change neither saves nor publishes the artifact.

## Multiline input and draft ownership

Open Claude Design's `Composer.tsx:1–8` documents a multiline-first shortcut: Enter inserts a newline, Cmd/Ctrl+Enter sends. This is an optional convention for prompt/design editors, not a new default for existing chat products. Preserve the product's chosen convention and show a compact hint when needed. Every submit shortcut still respects IME composition. Local attachment previews should appear promptly, while upload/pending/error state and removability remain explicit; a thumbnail is not an uploaded-file receipt.

CloudCLI's `useChatComposerState.ts:272–282` keys a draft to the selected session, using the project only before a session exists. Its queued operations retain the originating session separately from the currently displayed composer. For requested multi-conversation input, keep editor state and pending async work tied to stable conversation identity. On switching A→B, a late upload/send failure for A must not insert content into B, clear B's draft or attach A's queued card there. Preserve A's recoverable input under A's identity. Account/project/provider dimensions belong in that identity when the target system requires them; do not assume the source's session id is globally unique in a different product. Styling alone never enables durable storage or replay.

## Partial attachment rejection

For composers that accept multiple files, account for each candidate in a mixed batch. Route picker, drop and paste outcomes through the same composer validation, including rejections returned by the file input library. Where the product allows partial acceptance, retain eligible files and the draft, then show which files were refused, why, and how to recover. Include already attached files when applying count limits. Show rejection feedback near the attachment list, where it is available even when a refused file has no chip. Keep upload progress and server-side rejection distinct from a local eligibility check.

Check a mixed batch with only one slot left, including two files with the same name. Use separate candidate identities so a rejected file cannot put an error on another file's chip. Match the product's configured limits and language. A fresh attempt or dismiss action can clear the intake notice while leaving accepted files and the draft intact. If a library rejects the whole batch by design, explain that outcome explicitly.

### Attachments after a model switch

When supported formats vary by model or destination, treat the picker filter as a hint. Check the current target at intake, on target changes and again before sending. A successful upload only confirms storage. If a PDF becomes incompatible while uploading, a late success may update its upload state but must leave the incompatibility visible.

Keep the draft and eligible attachments. Name the affected file and offer removal or a compatible target where available. Block an ambiguous send until the user resolves it. Never silently omit a file or change models. Switching back should clear only the compatibility issue, preserving any upload failure. Handle an authoritative rejection with the same recoverable draft.

Check the context actually sent. If the request replays an earlier user PDF, explain that the conflict belongs to a previous turn even when the composer is empty. Offer a compatible target or an existing fresh-chat action without mutating history. Files outside the outgoing context should not block this turn.

Try switching away during upload, then switching back after success and after failure. Check both the visible reason and the outgoing file list. See [source and limits](sources.md#model-dependent-attachments).

## Escape during a running turn

When the product already lets Escape stop generation, give open menus, dialogs, active edits and IME composition the first chance to handle it. One press should dismiss the active layer or stop the turn according to focus and context. A document capture handler fires before the focused control, so a local propagation guard cannot undo an abort that already fired. Reuse the project's shortcut or overlay ownership mechanism and keep an explicit Stop control. Check Escape from a sidebar rename, a composer menu and an active dialog while a turn is running, then verify the existing stop behavior in its intended context.

CloudCLI's [attachment intake change](https://github.com/siteboon/claudecodeui/commit/d17b8a97d2ba66daa6a97e21b464f3cf5aab2506) and [Escape ownership change](https://github.com/siteboon/claudecodeui/commit/e3980d60082c047292497ace1aceec3905f8389c) are adjacent workbench evidence. At [b695914](https://github.com/siteboon/claudecodeui/tree/b6959148ec006f258d737e72bb630ff2e5e84672), inspect `src/modules/chat/` paths `hooks/useChatComposerState.ts`, `composer/AttachmentRejectionNotice.tsx`, `hooks/useEscapeToAbortSession.ts` and the corresponding `tests/attachmentRejections.test.tsx` and `tests/escapeToAbortSession.test.tsx`. The attachment notice is independent of accepted chips. The Escape hook checks focused fields and open layers during capture, and has no IME check. Its selectors, intake limits and event routing are project-specific. The repository uses AGPL-3.0-or-later with additional terms. This guidance draws on a static review of the code and tests.

## Mobile newlines and changing toolbar width

CloudCLI's newer composer leaves plain Enter unhandled when `(pointer: coarse)` matches, retaining the textarea's newline and using the send button for submission. Its tests mock the media query; they do not establish real soft-keyboard behavior. The useful correction is to keep multiline entry possible on a phone where Shift+Enter is unavailable. Preserve the product's desktop convention, IME protection and explicit send action. A multiline-first mode or a clear user setting can provide that path; do not silently change unrelated forms.

The source names its query helper `isSoftKeyboardEnvironment`, but pointer accuracy does not identify a keyboard or prove which input produced an event. [Media Queries Level 4, interaction media features](https://www.w3.org/TR/mediaqueries-4/#mf-interaction) explicitly separates pointing devices from keyboards. A tablet may pair a keyboard/mouse, and a touch laptop may use a virtual keyboard. Treat such queries as conservative defaults, keep an explicit input preference where needed, and verify physical and virtual keyboard paths separately. Preserve IME candidate confirmation before applying any send shortcut; do not adopt an unmeasured timing constant as a universal Safari fix.

The same update's `TokenUsageSummary.tsx:10–30,50–65` removes a decorative icon on narrow layouts and promotes rounded counts at unit boundaries to avoid wider intermediate strings such as `10.0K` or `1000K`. For an existing toolbar that shows changing usage, test the actual formatted labels across rounding boundaries, localization and large values. Remove optional decoration or reflow secondary controls before shrinking essential touch targets, clipping values or hiding send/model actions. Tabular figures equalize digit widths, not the width of whole labels as digits or units change; a minimum width can itself crowd a narrow row. Retain an accessible name, units and access to the precise value when compacting a count. No formatter, breakpoint, model usage service or source component is bundled here.

Forward-check the requested composer at phone and desktop widths: multiline entry without a physical Shift key; the established desktop shortcut; IME confirmation without sending; explicit send; and growing/localized counter text without obscured actions or page overflow. Emulation and mocked media queries do not establish Safari, a real input method or physical-device acceptance.

## Chat pane sizing and alignment

When a sidebar or artifact preview narrows an existing chat, let the centered content column fill the available pane below its comfortable reading width, with the usual edge padding. Keep the project's reading measure in wide panes. If toolbar controls need to wrap or compact, respond to the actual pane using a named inline-size container query where supported. Give the narrow layout a usable default and preserve the editor, draft and focus while the pane resizes.

Use the same width policy and usable horizontal bounds for the transcript column, composer and any notice or activity strip that visually belongs to the composer. A percentage resolves against its own containing block, so a padded composer, an absolutely positioned strip and a scrollable transcript can still disagree when they share a class. Prefer a shared width wrapper for the composer and its strip, and account for transcript padding and scrollbar space when aligning its column. At a fixed desktop viewport, open and close the side pane and check the edges with a scrolling transcript, a visible status row and a long toolbar label. Also check the smallest supported phone width, where essential actions still need to fit.

When a width change rewraps messages, keep a reader on the same visible message while preserving bottom following for someone who was already at the latest turn. If the existing scroller loses the reader's place, capture the visible message and its viewport offset before an app-controlled pane change and restore it after reflow. The [optional scroll helper](advanced-interactions.md#optional-local-scroll-helper) disables native [scroll anchoring](https://www.w3.org/TR/css-scroll-anchoring-1/#exclusion-api) on its viewport, so the application owns this restoration.

At [CloudCLI `de4c768`](https://github.com/siteboon/claudecodeui/tree/de4c768b04a162aa81667086e5599cab5713699a), `src/index.css` defines the width rule. Under `src/modules/chat/`, `composer/ChatComposer.tsx` matches the activity wrapper's insets to the composer padding and `transcript/ChatMessagesPane.tsx` applies the width rule in a separate scroller. The source supports the layout lesson. Its width constants and transcript geometry are project-specific. See the [CSS containing-block rules](https://www.w3.org/TR/CSS2/visudet.html#containing-block-details) for percentage sizing. See [sources and evidence](sources.md) for the license and verification scope.

## Long history without scroll jumps

CloudCLI's `LazyMessageRow.tsx:46–83` keeps a wrapper for each loaded row and replaces expensive offscreen content with its last measured height. `useChatSessionState.ts:117–130` captures a visible message and its viewport offset before history changes. These are useful implementation observations, not a required virtualization library or measured performance guarantee.

For asynchronous history, let the reader keep moving during the fetch. Immediately before inserting the older rows, capture a visible message ID and its top relative to the scroll pane. After layout, before paint, find that same message and add only the remaining offset difference (new minus saved) to the current scroll position. This accounts for any correction already made by the browser. Skip stale restores after a conversation change. If a virtualizer owns anchoring, use its API once.

Test with a delayed page. Scroll another 60 px while waiting and let a reply grow below. The message should stay where it was just before insertion. Restoring the request-time snapshot undoes those 60 px, and total height growth includes the unrelated reply. See the [CloudCLI evidence](sources.md#delayed-history).

If long history is actually slow, consider mounting fewer expensive rows while retaining that geometry. Distinguish loading fewer history records, mounting fewer subtrees, and skipping offscreen layout/paint; none alone proves full-list virtualization. Test zero-height and fractional-height rows, late images, theme/font/width changes, search jumps and the target browser. Preserve selection, in-page find and assistive-technology access when unmounting content; prefer the existing project's list primitive if it already solves the problem. Do not add lazy mounting to a short conversation just to copy this source.

## Sources screened out of this skill's baseline

`apexscaleai/claude-ui-design-system` and `ceorkm/claude-design-system` are generic design workflows powered by Claude, not evidence of Claude's own visual language. `VoltAgent/awesome-claude-design` is useful for discovery, not implementation evidence. `13point5/open-artifacts` is an archived historical reference; its age is not current-fidelity evidence. `chihebnabil/claude-ui` has conflicting README/license labels at the reviewed snapshot, so do not assume its reuse terms. `sahaj-b/claudeAI-frontend-clone` lacks a reviewed license. AionUi is an adjacent multi-agent product; its tokens do not define Claude colors. Reassess these only if a later revision supplies a concrete, relevant improvement.
