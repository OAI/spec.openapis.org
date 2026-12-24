---
owner: coolaj86
name: Tab-Separated Values
description: Line-oriented tabular data without quoting
media_types:
  - name: text/tab-separated-values
    iana: https://www.iana.org/assignments/media-types/text/tab-separated-values
    specifications:
    - name: IANA registration
      url: https://www.iana.org/assignments/media-types/text/tab-separated-values
      note: its inline BNF is the reference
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
A TSV document is modeled as a streamable array of objects — one per record, keyed by a name line consumed as syntax, with bare fields and values coerced to the record schema's property types.
{% endcapture %}

{% capture remarks %}
The name line is consumed as syntax: it supplies each record's keys, in order, and is not part of the data model.  Serialized cell values are strings, coerced to the record schema's property types as described in [Non-JSON Data](https://spec.openapis.org/oas/latest.html#non-json-data).

For strict interoperability, every entry in the name line is a property name of the record schema, and every record has the same number of fields as the name line.

The field delimiter is TAB and the record delimiter is NEWLINE.

Fields are bare — no quoting — but backslash escapes carry the delimiter, the record delimiter, and the escape character itself: `\t` for TAB, `\n` for NEWLINE, `\r` for carriage return, and `\\` for backslash. The IANA registration leaves escaping undefined; these are the simple escape sequences defined by ISO C (ISO/IEC 9899 §6.4.4.4), and MySQL, PostgreSQL, Linear TSV, and jq use the same mapping.

A raw field of exactly `\N` is NULL, not an empty string. It is checked before unescaping, so `\\N` is the literal string `\N`. Neither IANA nor ISO C defines `\N`; it is the convention used by MySQL and PostgreSQL for a null in tab-separated output, adopted here. An empty field is an empty string (or an empty array for a `text/csv` list), never null.

Non-string cells without a declared `contentMediaType` serialize as compact JSON; a column declares `contentMediaType` to opt into a different reading — `text/csv` for a flat sub-delimiter list, or another media type's serialization for objects. A `text/csv` list still cannot carry the sub-delimiter in an item. The default reading also covers null — a cell containing `null` parses as JSON null.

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
          contentMediaType: text/csv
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

... serializes as `text/tab-separated-values`:

```tsv
id	icon	title	tags	done
1	47494638396101000100800000000000ffffff2c00000000010001000002024401003b	Buy groceries	home,errands	true
2	47494638396101000100800000000000ffffff2c00000000010001000002024401003b	Review PR		false
```

Streamed one record at a time:

```yaml
responses:
  "200":
    description: A list of todos
    content:
      text/tab-separated-values:
        itemSchema:
          $ref: '#/components/schemas/todo'
```
{% endcapture %}

{% include media-type-entry.md summary=summary remarks=remarks examples=examples %}