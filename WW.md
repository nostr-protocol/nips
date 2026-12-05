# NIP-WW

## WYSIWYG HTML Content

`draft` `optional` `client`

`WW` is a working identifier, not an assigned NIP number. This document proposes
an opt-in HTML representation for WYSIWYG content. It is not an accepted change
to the Nostr protocol.

## Abstract

WYSIWYG (What You See Is What You Get) editors allow authors to compose formatted
content directly. This proposal defines how clients publish, recognize, sanitize,
and display that content as a restricted HTML fragment in a signed Nostr event.

The format supports headings, inline formatting, lists, quotations, code, links,
images, videos, and tables. It describes document content, not editor controls,
application behavior, or executable web pages. Exact pixels, fonts, and layout
are not guaranteed across clients.

The terms MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY are normative requirements.

## Scope and compatibility

This draft proposes an explicit exception to the plaintext convention for
`kind: 1` notes in [NIP-10](https://github.com/nostr-protocol/nips/blob/master/10.md).
That specification currently discourages HTML and Markdown in these notes.
Adopting this proposal would require reconciling that convention; the tag below
does not imply existing clients support or endorse HTML notes.

Only public `kind: 1` events are covered. No event kind is allocated by this
draft. Unmarked notes retain their existing interpretation. This proposal does
not alter the Markdown format of
[NIP-23](https://github.com/nostr-protocol/nips/blob/master/23.md), define an
encrypted-message format, or change event signing, relay messages, or event
immutability.

## Event format

A WYSIWYG HTML event MUST have:

- `kind` equal to `1`.
- Exactly one `content-format` tag, with exactly two elements:
  `["content-format", "text/html"]`.
- A `content` string containing an HTML fragment in the profile below.

The tag name and value are case-sensitive. This revision does not accept MIME
parameters, version suffixes, or alternative spellings. Duplicate, conflicting,
or malformed `content-format` tags MUST disable HTML interpretation, even when
one of them has the expected value. Clients MAY show such events as literal text
or mark the format as unsupported.

The fragment MUST NOT contain a doctype, document shell (`html`, `head`, or
`body`), editor-specific state, or executable content. The `content` value is
neither a JSON document inside the event nor a Markdown document. JSON escaping
of the outer event is distinct from HTML escaping inside the fragment.

Authors SHOULD publish content that requires no formatting as ordinary plaintext
notes without the tag. Publishers SHOULD remove empty formatting wrappers and
transient selection markers before signing.

### Example

This is an unsigned event template. The signer supplies the public key, event
identifier, and signature using
[NIP-01](https://github.com/nostr-protocol/nips/blob/master/01.md).

```json
{
  "kind": 1,
  "created_at": 1796342400,
  "tags": [
    ["content-format", "text/html"]
  ],
  "content": "<h2>A small update</h2><p>We support <strong>bold</strong>, <em>italic</em>, and <u>underlined</u> text.</p><ul><li>Readable on mobile</li><li>Keyboard accessible</li></ul><p><a href=\"https://example.com/details\">Read the details</a></p>"
}
```

## HTML content profile

Publishers MUST restrict output to the following elements. Receivers MUST apply
an allowlist sanitizer before inserting any fragment into a rendering document.
Support for optional visual presentation does not permit active content.

| Content | Elements |
| --- | --- |
| Paragraphs and breaks | `p`, `div`, `br`, `hr` |
| Headings | `h1`, `h2`, `h3`, `h4`, `h5`, `h6` |
| Inline formatting | `strong`, `b`, `em`, `i`, `u`, `s`, `strike`, `sub`, `sup`, `span` |
| Quotations and code | `blockquote`, `pre`, `code` |
| Lists | `ul`, `ol`, `li` |
| Links | `a` |
| Media | `img`, `video` |
| Tables | `table`, `thead`, `tbody`, `tfoot`, `tr`, `td`, `th` |
| Legacy editor output | `font` |

Publishers SHOULD prefer semantic elements such as `strong`, `em`, and `s` over
their presentational equivalents. Receivers MAY normalize equivalent markup in
the display copy. Legacy `font` elements MAY be converted to styled spans.

### Attributes

Only the attributes listed below are permitted in the content profile. All
others MUST be removed from the display copy. Receivers MAY add trusted
attributes of their own after sanitization.

| Element | Permitted attributes |
| --- | --- |
| All permitted elements | `style`, restricted below |
| `a` | `href`, `title` |
| `img` | `src`, `alt`, `width`, `height`, `title` |
| `video` | `src`, `width`, `height`, `controls`, `preload` |
| `td`, `th` | `colspan`, `rowspan` |
| `font` | `face`, `size`, `color` |

Widths and heights in attributes MUST be positive decimal integers. Row and
column spans MUST be positive decimal integers. Receivers MUST impose bounds
appropriate to their layout and resource limits; malformed values MUST be
discarded. Publishers SHOULD avoid merged cells when ordinary cells suffice.

The legacy `font` size attribute accepts integers `1` through `7`. Font face
and color values MUST be validated as font-family and color values respectively.

Event handlers, `id`, `class`, `name`, `contenteditable`, `tabindex`, `data-*`,
and namespace attributes are not part of this profile. In particular, content
MUST NOT bind itself to a receiving application's styles, scripts, or DOM names.

### Inline styles

Receivers MAY support these CSS properties:

```text
color background-color font-family font-size font-weight font-style
text-decoration text-align line-height margin-left width height float
```

All other properties MUST be removed. Supporting a property requires parsing
and validating its value against that property's grammar, not merely checking
the property name. Values MUST NOT trigger network requests or refer to host
application variables. URL functions, custom properties, `var()`, executable
expressions, and CSS at-rules MUST NOT be accepted, including escaped forms.

Fonts MUST resolve to locally available fonts or generic font families; remote
font loading is not permitted. Publishers SHOULD include generic fallbacks.
Clients MAY clamp sizes, spacing, and dimensions, disable floating, substitute
fonts, or override colors for contrast and user preferences. `!important`
priority MUST be removed so content cannot override those protections.

Clients that do not support inline styles MUST discard them while retaining
safe elements and their text. Style loss MUST NOT cause content execution or
prevent a readable fallback.

### Links

`href` values MUST be absolute URLs with an `https`, `http`, `mailto`, or `tel`
scheme. Relative and protocol-relative URLs are not supported. Receivers MUST
validate the parsed URL after HTML entity decoding; prefix matching alone is
insufficient. Invalid or disallowed URLs MUST be removed while preserving link
text. Links MUST NOT activate automatically.

Receivers control navigation behavior. If opening another browsing context,
they MUST prevent the destination from accessing the originating context, for
example with `rel="noopener noreferrer"`. Content MUST NOT select an application
frame or named browsing context as its navigation target.

Other URI schemes, including `javascript`, `data`, `blob`, and `file`, MUST NOT
be navigable through this profile. A future revision may define additional
schemes explicitly.

### Images and videos

Media `src` values MUST be absolute HTTP or HTTPS URLs. HTTPS SHOULD be used.
Embedded file data, iframe players, plugins, and script-based media widgets are
not supported. Invalid media sources MUST NOT be loaded.

Images SHOULD include meaningful `alt` text; decorative images SHOULD use an
empty `alt`. Videos MUST expose receiver-controlled playback controls, MUST NOT
autoplay, and SHOULD default to `preload="none"`. A receiver MAY replace media
with a description, a safe link, or a load-on-demand placeholder.

Remote media can disclose a reader's IP address and viewing activity. Receivers
SHOULD offer a way to block automatic loading and SHOULD suppress referrer
information. A proxy MUST validate destinations and redirects to prevent
server-side request forgery, including access to private and local networks.

An event signature authenticates the URL string, not the bytes later served
from that URL. Media hosting, uploading, availability, and content integrity are
outside this proposal.

## Sanitization and rendering

Receivers MUST treat all event content as untrusted, including signed events
from known authors. Rendering MUST follow this sequence:

1. Verify the original event according to NIP-01 before treating its authorship
   as authenticated. Never sanitize or normalize the signed string first.
2. Check the kind and exact format-tag requirements. Never infer HTML support
   from angle brackets, a media URL, or an author's identity.
3. Parse the fragment in a non-executing context that does not fetch resources
   before validation. Apply element, attribute, URL, and CSS allowlists.
4. Render only the sanitized result in a content container isolated from
   application styles and behavior. Use a restrictive content security policy
   where available as additional protection, not as a substitute for sanitizing.
5. Preserve the original event separately for signature verification, forwarding,
   storage, and export. Never relay the sanitized copy as the signed event.

Receivers MUST remove scripts, stylesheets, embedded browsing contexts,
executable objects, forms, interactive form controls, SVG, MathML, templates,
and other active content, including their subtrees. For other unsupported
passive wrappers, receivers SHOULD preserve safely sanitized child text and
elements. HTML comments MUST be discarded from the display copy.

Sanitizers MUST account for HTML parser error recovery, foreign namespaces,
entity decoding, and markup that changes meaning when serialized and reparsed.
Regular-expression replacement alone is not sufficient. Clients SHOULD use a
maintained sanitizer and test the final insertion path, not just string output.

Clients MUST impose resource limits on content size, nesting, table dimensions,
and media count. They MAY refuse to render oversized or excessively complex
content, while offering a bounded text preview. No fixed relay size allowance
is implied by this NIP.

## Plain-text fallback

A supporting client unable or unwilling to render HTML SHOULD derive text from
the sanitized fragment. It SHOULD:

- Preserve paragraph and line boundaries and readable list-item separation.
- Preserve code whitespace where practical.
- Include a link's destination when it differs from the visible label.
- Use image descriptions and media URLs in place of media.
- Separate table cells and rows so their text remains understandable.

Fallback extraction MUST NOT execute content or load resources. A client MAY
instead show escaped literal markup, provided it remains inert. Unmarked notes
MUST NOT be passed through HTML parsing as part of this proposal's rendering
path; they remain plaintext even if they resemble a fragment.

Existing clients that do not implement NIP-WW may show the raw markup. This
proposal cannot make those clients render formatted content. Publishers SHOULD
make that interoperability limitation visible when choosing an HTML format.

## Threads, relays, and editing

Within the proposed kind-1 exception, threading and participant tags retain the
meaning specified by NIP-10. Every HTML reply MUST carry its own format tag;
format MUST NOT be inherited from a parent. A plaintext reply to an HTML note
remains plaintext.

Relays MAY store and deliver these events using ordinary NIP-01 operations,
subject to their existing policies. They are not required to parse or sanitize
HTML. `content-format` is a multi-letter tag; this proposal does not require
relays to index it or support a `#content-format` subscription filter. Clients
can inspect tags after receiving kind-1 events.

Published kind-1 events remain immutable. Editing a local draft is unrestricted,
but publishing changed content creates a new signed event. This draft defines
no replacement, revision-linking, or remote editing mechanism.

Encrypted events MUST NOT be interpreted as HTML merely because their ciphertext
event carries a format tag. Any future encrypted binding needs its own explicit,
authenticated format negotiation after decryption and the same rendering trust
boundary.

## Conformance examples

| Input | Required behavior |
| --- | --- |
| Kind 1, no format tag, content `<b>hello</b>` | Display literal text; do not enable HTML |
| Kind 1, one exact tag, content `<strong>hello</strong>` | Render safe emphasis or provide text fallback |
| Kind 1, two format tags, even if identical | Do not enable HTML |
| Kind 1, `text/html; charset=utf-8` | Unsupported declaration; do not enable HTML |
| Another kind with the exact tag | Outside this specification; do not enable HTML under these rules |
| Marked fragment containing a script or an event handler | Remove active content before rendering |
| Marked fragment linking to a disallowed URL scheme | Retain label as inert text; remove destination |
| Marked fragment containing a remote image | Validate the URL; apply reader loading policy |
| Marked fragment with unsupported CSS | Drop unsupported declarations; preserve readable content |

Publishers and receivers SHOULD test combined inline formatting, Unicode text,
HTML escaping, malformed markup, nested lists, media-only content, table limits,
mixed formatting, and plain-text extraction. Security tests SHOULD include
encoded URL schemes, CSS escapes, namespace confusion, DOM clobbering attempts,
and serialization/reparse attacks.

## Open standardization questions

- Should a dedicated event kind replace the proposed kind-1 exception before
  standardization, avoiding conflict with existing plaintext expectations?
- Should a future profile add Nostr URI links or richer accessible table markup?
- Is an explicit profile version needed before incompatible extensions appear?

These questions do not allocate a kind, assign a NIP number, or authorize clients
to interpret additional content formats implicitly.
