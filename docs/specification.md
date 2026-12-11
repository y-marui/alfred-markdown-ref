---
description: "Normative specification of the Workflow's behavior: entry points, the reference renumbering rules and definitions block, privacy, failure behavior via status variable, accessibility, and architecture support."
---
# Alfred Workflow Specification

## Scope

The Workflow renumbers Markdown reference-style links in a block of text.
It never reads or writes files; it only reads the selection or clipboard's
plain text and writes back the renumbered plain text via Alfred's own
Clipboard Output node.

## Entry points

- **Universal Action**, labeled "Markdown REF (Selection)", on the current
  selection. Always starts numbering from 1.
- **`mdref` keyword**, against the system clipboard's plain-text content. An
  optional trailing number sets the start number, e.g. `mdref 3`; omitted or
  empty defaults to 1.

Both are fully wired in `workflow/info.plist` and usable immediately on
import — see [ADR 0003](decisions/0003-compatibility.md). Alfred also
auto-lists the `mdref` keyword itself (labeled plain "Markdown REF") as a
separate Universal Action candidate — a platform behavior, not something
this workflow opts into; the "(Selection)" suffix on the real Universal
Action's label exists specifically to distinguish it from that auto-added
entry. See [ADR 0005](decisions/0005-universal-action-keyword-collision.md).

## Behavior

A bracketed span `[X]` is treated as a reference only when `X` is 1-3
characters long; a longer span (e.g. `[AAAA]`, a URL used as its own link
text) is left untouched.

Every reference is renumbered sequentially, starting from the entry point's
start number, in the order it first appears in the text (scanning both body
usages and `[X]: url` definition lines — whichever comes first in the text
wins). Every reference then gets exactly one `[N]:` definition line at the
bottom of the text, in one block, sorted by number, separated from the body
by a single blank line — a reference with no original definition gets a
blank entry (`[N]:`, nothing after the colon) rather than being omitted or
left at its original label, so the numbering is always contiguous and no
leftover original label can collide with a newly-assigned number. See
[ADR 0004](decisions/0004-blank-entries-for-undefined-references.md).

Full examples are in [README.md](../README.md#usage).

## Privacy

The Workflow processes selected/clipboard text locally, without telemetry or network transmission.

## Failure behavior

An invalid start value (non-numeric, or `<= 0`), or empty input text (an
empty clipboard/selection, or a clipboard holding non-text content such as
an image — Alfred's `{clipboard}` placeholder resolves to an empty string
in both cases), is reported via a native Post Notification node instead of
Alfred's Clipboard Output node. The binary always prints Alfred's
workflow-variables JSON envelope with a `status` variable ("ok"/"error");
`workflow/info.plist`'s Conditional node routes `status: error` to the
notification (showing the `message` variable) and everything else to
Clipboard Output, so a failure's empty `arg` never reaches the clipboard and
the original clipboard/selection is left untouched. See
`cmd/markdown-ref-alfred/main.go`'s `fail`/`succeed` functions and
[ADR 0006](decisions/0006-native-error-branching.md).

## Accessibility and keyboard flow

All interaction happens through Alfred's native Universal Action and
keyword UI. The Workflow builds no custom window — see
[docs/ui-design.md](ui-design.md).

## Architecture support

macOS, Intel or Apple Silicon, via a universal (`lipo`) binary — see
[ADR 0003](decisions/0003-compatibility.md) for the minimum Alfred version.
