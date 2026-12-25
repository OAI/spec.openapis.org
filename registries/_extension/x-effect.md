---
owner: itguruhaseeb
issue:
description: Declares what a successful call to an operation does, namely whether it changes state, whether and how that can be undone, and whether anything leaves the API.
schema:
  oneOf:
    - type: string
      enum: [none, add, change, remove]
    - type: object
      required: [state]
      properties:
        state:
          type: string
          enum: [none, add, change, remove]
        idempotent:
          type: boolean
        undo:
          type: object
          required: [by, operationId]
          properties:
            by:
              type: string
              enum: [restore, compensate]
            operationId:
              type: string
            within:
              type: string
        external:
          type: array
          items:
            type: string
        scope:
          type: string
          enum: [one, many, all]
        preview:
          type: object
          required: [parameter]
          properties:
            parameter:
              type: string
            value: {}
        description:
          type: string
objects: [ "Operation Object" ]
layout: default
---

{% capture summary %}
The `x-effect` extension declares what a successful call to an operation does. Software that calls APIs on behalf of people, such as an AI agent or the gateway in front of it, uses the declaration to decide whether a call can run without asking a person, and what can be done if the call was a mistake. The HTTP method does not say this for `POST`, and has no notion of undo.

The value is a string, as shorthand for `state` alone, or an object with these fields:

|Field Name|Type|Description|
|---|:---:|---|
|state|`string`|**REQUIRED**. `none`: nothing changes. `add`: something new is created. `change`: something that existed is altered. `remove`: something that existed is deleted or made unavailable.|
|idempotent|`boolean`|Whether repeating the same call leaves the same result as making it once. Defaults to `true` when nothing changes, and otherwise to what the HTTP method implies.|
|undo|`object`|The operation that takes the effect back: `by` (`restore` puts things back as they were, `compensate` makes good without erasing, as a refund does), `operationId`, and optionally `within`, an ISO 8601 duration.|
|external|`[string]`|Effects that leave the API: `message`, `payment`, `physical`, `publication`, `access`, `execution`, or a value starting with `x-`.|
|scope|`string`|How much one call can touch: `one` (default), `many` or `all`.|
|preview|`object`|A form of the call that changes nothing: the `parameter` that selects it and its `value` (default `true`).|
|description|`string`|A note for people.|

A declaration is a claim by the author of the description. The specification says how a consumer derives an effect class (`read`, `reversible`, `compensable` or `irreversible`) and the Model Context Protocol tool annotations from it, and when a consumer may rely on it.

The extension describes what a call does. What the data is belongs to other entries in this registry, such as `x-data-classification` and `x-sensitive-data`.

It can appear as a property in the following objects: `{{page.objects|jsonify}}`.

References:
- [Operation Effects, version 0.1](https://github.com/itguruhaseeb/kronborg/blob/main/standards/operation-effects.md): the specification, with a JSON Schema and 50 test vectors.
- [JSON Schema](https://github.com/itguruhaseeb/kronborg/blob/main/standards/schemas/x-effect.schema.json): the complete schema. The one on this page leaves out patterns and descriptions.
- [Discussion #5255](https://github.com/OAI/OpenAPI-Specification/discussions/5255): the request for standard metadata about the effects of operations.
- [Can it be undone?](https://itguruhaseeb.github.io/kronborg/): a page that checks an API description in the browser and shows which operations state their effect. The description is not uploaded.

Used by: (informational)

* [Kronborg](https://github.com/itguruhaseeb/kronborg): Rust and Python implementations that pass every test vector, and a gateway that applies the declarations to tools for AI agents.
{% endcapture %}

{% capture example %}
```yaml
openapi: 3.1.0
info:
  title: Orders
  version: 1.0.0
paths:
  /orders/{id}:
    get:
      operationId: getOrder
      x-effect: none
  /orders/{id}/cancel:
    post:
      operationId: cancelOrder
      x-effect:
        state: change
        undo:
          by: restore
          operationId: reopenOrder
          within: P7D
  /orders/{id}/refund:
    post:
      operationId: refundOrder
      x-effect:
        state: change
        external: [payment]
        preview:
          parameter: dry_run
```
{% endcapture %}

{% include extension-entry.md summary=summary example=example %}
