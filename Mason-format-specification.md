Mason is "work in progress" and does not yet have a settled specification. For now you will have to rely on the [feature list](https://github.com/JornWildt/Mason/wiki/Mason-features).

If you are interested in updates to the specification then please sign up to the [Mason mailing list](https://groups.google.com/d/forum/mason-media-type).

**PLEASE DO NOT EDIT THIS AS IT WILL BE REPLACED FROM OTHER SOURCE**

# WORK IN PROGRESS

Mason reserves the character '@' as a prefix for Mason property names. The prefix character is not used for all Mason properties - only for those that co-exists with properties from the basic payload data, like for instance @meta, @links and @error which can be mixed with API data. Other property names like "template" or "parameters" are only used in contexts where it is not allowed to mix data in, so these properties does not use the '@' prefix.

TO-DO
- Include examples!
- Define words like "client", "API", "resource", "response", "user agent", "payload", "root object" and so on. ("Mason document" might be a good candidate)
- Clean up use of above words.
- About adding new properties (clients should ignore unknown properties)
- Is it "property", "object", "element" or something else when talking about a specific feature?


## Reserved property names

This is the complete list of reserved property names and their semantics.

### `@meta`

The `@meta` property is OPTIONAL. Its value MUST be an object.

The @meta object contains information targeted at the client developers exploring or debugging the API and as such it can safely be ignored in production.

The intention of the @meta information is to document and highlight details about the API and as such it should be handled specially by a generic Mason browser. How the information should be highlighted depends on the client type and is not part of the specification.

**Example**:

```json
"@meta": {
    "@title": "Issue",
    "@description": "This resource represents a single issue with its data and related actions.",
    "@links": {
        "terms-of-service": {
            "href": "...",
            "title": "Terms of service"
        }
    }
}
```

The `@meta`property is OPTIONAL and can only be used in the root object. Clients can safely ignore the `@meta` property.

#### `@title`
Desccriptive title for the resource.

#### `@description`
Description of the resource.

#### `@links`
Links to other resources. For instance API documentation or terms of service.


### `@namespaces`

The `@namespaces` property is OPTIONAL. Its value MUST be an object.

**Example**:

```json
"@namespaces": {
  "is": {
    "name": "http://issue-tracker-reltypes.org/rels#"
  }
}
```

#### `<prefix>` (indexer)

#### `name`


### `@links`

The `@links` property is OPTIONAL. Its value MUST be an object.

Links represents a relationship between the current resource and another resource. The relationship between the two resources is assigned a name (relationship type) which is used by the client to locate the link in the Mason document.

**Example**:

```json
"@links": {
  // Standard IANA link
  "self": {
    "href": "..."
  },

  // Non standard link identified by a curie
  "is:contact": {
    "href": "...",
    "title": "Complete contact information in standard formats such as vCard and jCard"
  },

  // Non standard link identified by a complete URI
  "http://issue-tracker-reltypes.org/rels#logo": {
    "href": "...",
    "title": "Image of the logo for this instance of issue tracker.",
    "type": "image/png"
  },

  // Link with alternate URLs for other types
  "is:contact": {
    "href": "...",
    "title": "Contact information as vCard",
    "type": "text/vcard",
    "alt": [
      {
        "href": "...",
        "title": "Contact information as jCard",
        "type": "application/vcard+json"
      }
    ]
  }
}
```


#### `<rel-type>` (indexer)

#### `href`

#### `title`

#### `type`

#### `alt`


### `@link-templates`

#### `<name>` (indexer)

#### `template`

#### `title`

#### `description`

#### `parameters`

#### `parameters[].name`

#### `parameters[].description`


### `@actions`

Action types
- void
- json
- json-files
- file

#### `<name>` (indexer)

#### `type`

#### `href`

#### `title`

#### `description`

#### `schemaUrl`

#### `template`

#### `jsonFile`

#### `files`

#### `files[].name`

#### `files[].description`


### `@error`

This element

#### `@id`

#### `@message`

#### `@code`

#### `@messages`

#### `@details`

#### `@httpStatusCode`

#### `@links`

#### `@time`

