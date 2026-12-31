---
owner: lornajane
issue:
description: "External links with `kind: api-docs` are human-readable API documentation."
layout: default
---

{% capture summary %}
An `externalLinks` array entry with `kind: api-docs` points to human-readable API documentation.
The documentation may cover the whole API, or the specific item that the link belongs to.
{% endcapture %}

{% include externallink-kind-entry.md summary=summary %}
