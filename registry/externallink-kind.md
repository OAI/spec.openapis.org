---
title: External Link Kinds Registry
layout: default
permalink: /registry/externallink-kind/index.html
parent: Registries
---

# External Link Kinds Registry

> **Draft:** this registry is a work in progress. It supports a feature proposed for OpenAPI 3.3, which has not been released, so its contents may change.

## Supporting Versions

OpenAPI 3.3 introduced support for the `externalLinks` array as a successor to the single-url `externalDocs` field. Each item in the array has a `url` property and may optionally include a `kind` property to indicate what type (or what kind) of content is being linked to. An `externalLinks` entry can be added to the root object, operations, tags, and schemas.

## Contributing

To add an additional `kind` of external link to the registry please raise a [Pull Request](https://github.com/OAI/spec.openapis.org/pulls) against the `main` branch and add a new Markdown file to the folder `registries/_externallink-kind`. The name of the file is considered the registration entry, ignoring the file extension. Alternatively you can open an [Issue](https://github.com/OAI/OpenAPI-Specification/issues) to discuss a registry value.

## Values

|Value|Description|
|---|---|
{% for value in site.externallink-kind %}| <a href="./{{ value.slug }}.html">{{ value.slug }}</a> | {{ value.description }} |
{% endfor %}
