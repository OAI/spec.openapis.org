---
owner: coolaj86
name: Comma-Separated Values
description: Line-oriented tabular data with quoting
media_types:
  - name: text/csv
    iana: https://www.iana.org/assignments/media-types/text/csv
    specifications:
    - name: RFC4180
      url: https://www.rfc-editor.org/rfc/rfc4180.html
references:
  - section: Sequential Media Types
    anchor: sequential-media-types
    parentObject: Media Type Object
    parentAnchor: media-type-object
  - section: Streaming Sequential Media Types
    anchor: streaming-sequential-media-types
    parentObject: Media Type Object
    parentAnchor: media-type-object
  - section: Parsing and Serializing
    anchor: parsing-and-serializing
    parentObject: Schema Object
    parentAnchor: schema-object
  - section: Non-JSON Data
    anchor: non-json-data
    parentObject: Schema Object
    parentAnchor: schema-object
layout: default
---

{% capture summary %}
A CSV document is modeled as a streamable array of objects — one per record, keyed by a header line consumed as syntax, with bare or quoted fields and values coerced to the record schema's property types.
{% endcapture %}

{% capture remarks %}
The header line is consumed as syntax: it supplies each record's keys, in order, and is not part of the data model.  `Content-Type: text/csv; header=present` states this explicitly; the parameter is implicit when omitted.  Serialized cell values are strings, coerced to the record schema's property types as described in [Non-JSON Data](https://spec.openapis.org/oas/latest.html#non-json-data).

For strict interoperability, every entry in the header line is a property name of the record schema, and every record has the same number of fields as the header line.

The field delimiter is COMMA and the record delimiter is CRLF.  An application may specify different characters; the data model and the schema are the same regardless of which characters are chosen.

A field is quoted with DQUOTE only when it contains COMMA, CRLF, or DQUOTE; inside a quoted field a DQUOTE is doubled and a CRLF may appear, so any string can be represented.

Lenient parsing accepts either NEWLINE or CRLF as the record delimiter, and accepts unquoted fields that contain neither the field nor the record delimiter; a bare DQUOTE is read literally.

Non-string cells without a declared `contentMediaType` serialize as compact JSON; a column declares `contentMediaType` to opt into a different reading — `text/csv` for a flat sub-delimiter list, or another media type's serialization for objects.

All of text/tab-separated-values is valid to be embedded in text/csv — quoting represents the tabs and newlines that bare fields cannot.  A text/csv fragment without tabs or newlines embeds in a text/tab-separated-values field as a single array, via `contentMediaType`.  A lenient CSV parser with the field delimiter set to TAB reproduces text/tab-separated-values parsing, except that a field beginning with DQUOTE opens a quoted field: `"x"` parses as `x`.  But when records nest JSON or other formats that may contain quotes but not tabs or newlines, text/tab-separated-values efficiently passes those quotes through bare fields, with no escaping.
{% endcapture %}

{% capture examples %}
This schema describes todo records with typed columns:

```yaml
components:
  schemas:
    todo:
      type: object
      required: [ id, title ]
      properties:
        id:
          type: integer
        icon:
          type: string
          contentMediaType: image/gif
          contentEncoding: base16
        title:
          type: string
        tags:
          type: array
          items:
            type: string
          contentMediaType: text/tab-separated-values
        done:
          type: boolean
```

The data model:

```json
[
  { "id": 1, "icon": "47494638396101000100800000000000ffffff2c00000000010001000002024401003b", "title": "Buy groceries", "tags": ["home", "errands"], "done": true },
  { "id": 2, "icon": "47494638396101000100800000000000ffffff2c00000000010001000002024401003b", "title": "Review PR", "tags": [], "done": false }
]
```

... serializes as `text/csv; header=present`:

```csv
id,icon,title,tags,done
1,47494638396101000100800000000000ffffff2c00000000010001000002024401003b,Buy groceries,home	errands,true
2,47494638396101000100800000000000ffffff2c00000000010001000002024401003b,Review PR,,false
```

Streamed one record at a time:

```yaml
responses:
  "200":
    description: A list of todos
    content:
      text/csv:
        itemSchema:
          $ref: '#/components/schemas/todo'
```
{% endcapture %}

{% include media-type-entry.md summary=summary remarks=remarks examples=examples %}