# Changelog

## 0.6.4

- Return the Unicode character a Symbol, Wingdings, Wingdings 2, Wingdings 3, Webdings or Monotype Sorts bullet draws as its `listLabel`, instead of the character code the font maps to that picture. The label style of such a bullet names no font family. The paragraph's `bullet` keeps the original character and font.

## 0.6.3

- Draw a PowerPoint table that names no table style without one. The default style of the table style list applies to newly inserted tables only, so such a table no longer takes its header, first-column and banded-row fills or its text colours.
- Inherit the text of shapes that are not placeholders from the presentation's default text style. The master's `otherStyle` no longer overrides it, so a text box without a font size takes the presentation default.
- Apply the list style of a shape's own text body to its paragraphs, so text that takes its bullet, margins or run defaults from the shape's `a:lstStyle` no longer loses them.
- Report the highlight colour of a text run as `highlight`.

## 0.6.2

- Draw no outline for a PowerPoint shape whose line names no fill and whose style references no theme line. A line width, dash or other property alone no longer produces a black outline.
- Inherit each line property of a placeholder separately from its layout and master, so a slide line that only sets a width keeps the inherited fill, dash, join and line ends.

## 0.6.1

- Read only the layouts and masters that slides use during content extraction, and skip building layout and master nodes that the content result omits. Warnings from content extraction cover the slides and the parts they use.
- Return in-memory content without serializing it to measure its size. The structure, word, table, text and asset limits still apply.
- Omit the list label of an empty PowerPoint paragraph and keep it out of the numbering sequence.

## 0.5.10

- Resolve slide-number fields in slides and notes using the presentation’s starting number and slide order.

## 0.5.8

- Expose structured extraction with raw media and optional body text, including reuse of an inspected PowerPoint package.
- Reduce the time and memory needed to extract content from presentations with custom drawings while preserving the full rendering model and XML limits.

## 0.5.7

- Resolve embedded picture representations using the declared relationship mode, including relative external targets and SVG fallbacks.
- Store XML string ranges in two words to reduce memory use when parsing presentations with large drawings.

## 0.5.6

- Expose `PptxPackage` so callers can inspect presentation parts once and reuse their decompressed contents during parsing.
- Reduce the cost of formatting drawing coordinates and tracking XML namespaces while preserving drawing paths and source identity.

## 0.5.5

- Reuse normalized drawing paths in shared slide layouts and masters.
- Expose the SHA-256 of the original input through `PresentationDocument::source_sha256`.

## 0.5.4

- Bound sparse chart-cache expansion across a presentation and decode cached categories and numbers directly into their native arrays.

## 0.5.3

- Expose slide text in native reading order and retain declared title placeholders in structured blocks.

## 0.5.2

- Update the shared OpenDocument media reader and its dependent crates.

## 0.5.1

- Update the shared OpenDocument, artwork and chart dependencies.

## 0.5.0

- Recover text from OpenDocument chart previews, vector images and embedded objects, including modern SVM, SVG, WMF and EMF text records, with bounded extraction and source metadata.
- Order extracted OpenDocument objects geometrically without changing drawing order, object identity or source paths; tolerate sub-point edge overlaps and preserve ambiguous regions.
- Resolve cached slide fields and transparent text wrappers, and avoid resolving unused style properties.
- Add `ObjectText`, `NodeMetadata.text_content`, `BlockNodeInput.text_content`, and `presentation_node_reading_order`; Rust struct literals must initialize the new fields. Older serialized models remain readable.
- Update the shared OpenDocument, artwork and chart dependencies and the WebAssembly bindings.

## 0.4.1

- Render supported OpenDocument charts and enhanced drawing geometry, retain chart styles and scatter/bubble domains, and expose cached chart data through existing extraction APIs.

## 0.4.0

- Read OpenDocument presentations and drawings (`.odp`, `.otp`, `.fodp`, `.odg`, `.otg`, `.fodg`) into `PresentationDocument` through the new `duke-odf` crate; see [OpenDocument input](../../docs/opendocument.md) for what is imported.
- `PresentationFormat` has new `Odp` and `Odg` variants, reported as `odp` and `odg`. Exhaustive Rust matches on the format need the new arms.
- `duke-slides-wasm` reports the new formats and needs no new export.

## 0.3.0

- Add bounded presentation bundles with rich paragraph inlines, slide manifests, comments, shared chart data, and deduplicated assets.
- Add semantic HTML export with merged HTML/Markdown/CSV tables, asset substitutions, and content overrides using shared Office export types.
- Preserve chart part names and expose the shared lossless chart-data contract independently of rendering. The new public `SlideNode::Chart` field requires updates to exhaustive Rust patterns and constructors.
- Improve inherited text styles and bullet formatting, and use SIMD base64 when available in WebAssembly.
- Add native and WASM extraction limits, bounded bundle parse defaults, and matching JSON export entry points while preserving citation references.

## 0.2.2

- Look up cached shape artwork by a memoized keyed hash and build the owned cache key only when a shape is stored, with unchanged output.
- Build each part's relationship cache key once instead of once per shape.
- Skip subtrees that cannot contain a match when collecting XML descendants.
- Settle XML name comparisons on length and first byte before comparing the full name.
- Detect namespace declarations and namespace-tracking triggers with plain byte searches.

## 0.2.1

- Enable runtime-checked ARM SHA-256 acceleration in standalone builds, preserving exact document identity and parser outputs.
- Avoid resolving unused XML attribute values during name lookups.
- Read run-style attributes in one pass and prevent foreign-qualified attributes from masking unqualified style values.
- Use native SIMD base64 encoding for presentation assets while preserving the existing WASM output.
- Avoid allocating lowercase copies when parsing Boolean XML attributes.
- Reuse validated XML text when detecting namespace-retained source.
- Use portable curve math in the shared geometry dependency graph to align native and WASM artwork calculations.

## 0.2.0

- Add source-grounded presentation blocks for objects, paragraphs, merged table origins and optional words and notes.
- Assign exact-input SHA-256 document identity to native, deferred and retained parses.
- Include slide occurrence, node path, source-part identity and UTF-16 ranges in citation references.
- Expose a lightweight extraction input for WASM consumers, excluding assets and generated artwork from the return trip.
- Add the optional `document_id` field to `PresentationDocument`; downstream Rust struct literals must supply it. Serialized older models remain deserializable, but citation extraction requires a model reparsed with source identity.
