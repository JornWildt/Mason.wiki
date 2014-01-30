Mason is "work in progress" and does not yet have a settled specification. For now you will have to rely on the [feature list](https://github.com/JornWildt/Mason/wiki/Mason-features).

If you are interested in updates to the specification then please sign up to the [Mason mailing list](https://groups.google.com/d/forum/mason-media-type).

**PLEASE DO NOT EDIT THIS AS IT WILL BE REPLACED FROM OTHER SOURCE**

# WORK IN PROGRESS

Mason reserves the character '@' as a prefix for Mason property names. The prefix character is not used for all Mason properties - only for those that co-exists with properties from the basic payload data, like for instance @meta, @links and @error which can be mixed with API data. Other property names like "template" or "parameters" are only used in contexts where it is not allowed to mix data in, so these properties does not use the '@' prefix.

TO-DO
- Include examples!
- Define words like "client", "API", "resource", "response", "user agent", "payload", "root object" and so on. ("Mason document" might be a good candidate), "API data object"
- Clean up use of above words.
- About adding new properties (clients should ignore unknown properties)
- Is it "property", "object", "element" or something else when talking about a specific feature?


## Reserved property names

This is the complete list of reserved property names and their semantics.

### `@meta`
This property is OPTIONAL and MUST be an object value if present. It is not restricted to the root object and may occur in any nested data object.

The meta object contains information targeted at the client developers exploring or debugging the API and as such it can safely be ignored in production. The intention of the meta information is to document and highlight details about the API but it is not restricted to this use.

The meta object can be extended with additional application specific properties and thus Mason's meta properties must be prefixed with '@'.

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

#### Properties

##### `@title`
This property is OPTIONAL and MUST be a string value if present. It contains a descriptive title.

##### `@description`
This property is OPTIONAL and MUST be a string value if present. It contains descriptive text.

##### `@links`
This property is OPTIONAL and MUST be an object with links if present. It defines links to other resources - for instance API documentation or terms of service.

### `@namespaces`

The `@namespaces` property is OPTIONAL. Its value MUST be an object. It can only occur in the root object - Mason does not support nested namespace declarations.

The namespace object declares shorthand prefixes of URIs for link relations. Property names are used to define prefixes and property values must be objects defining the URI using the `name` property.

Namespaces are used to expand curies used in link relations (also link templates) and action names.

**Example**:

```json
"@namespaces": {
  "is": {
    "name": "http://issue-tracker-reltypes.org/rels#"
  }
}
```

#### `<prefix>` (indexer)
 Its value MUST be a string.

#### `name`
This property is REQUIRED and MUST be a string value. It contains the URI for the namespace.


### `@links`

The `@links` property is OPTIONAL and it MUST be an object value. It is not restricted to the root object and may occur in any nested API data object.

Links represents a relationship between one resource and another as described in [RFC 5988 Web Linking](http://tools.ietf.org/search/rfc5988). The relationship between the two resources is assigned a name (relationship type) which is used by the client to locate the link in the Mason document.

The `@links` property contains a set of link objects indexed by their relationship type. The relationship type can either be a simple predefined token from the [IANA relationship registry](http://www.iana.org/assignments/link-relations/link-relations.xhtml), a curie or a complete URI.

A link object is not extendable and thus its property names need not be prefixed with '@'.

**Examples**:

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
Links are identified by their relationship type which is used as an indexer in the `@links` object.

#### `href`
This property is REQUIRED and MUST be a string value. 

The `href` property of a link contains the target URI of the link.

#### `title`
This property is OPTIONAL and MUST be a string value if present.


#### `type`

This property is OPTIONAL and MUST be a string value if present.

#### `alt`

This property is OPTIONAL and MUST be an array of link objects if present.


### `@link-templates`

This property is OPTIONAL and MUST be an object if present.

The link-templates object contains a set of link-template objects indexed by their name.

A link template object is not extendable and thus its property names need not be prefixed with '@'.

#### `<name>` (indexer)

#### `template`

#### `title`

#### `description`

#### `parameters`

#### `parameters[].name`

#### `parameters[].description`


### `@actions`

The `@actions` property is OPTIONAL. Its value MUST be an object. It can occur any where in a Mason document.

The `@actions` property contains a set of action objects indexed by their name.

Action types
- void
- json
- json-files
- file

An action object is not extendable and thus its property names need not be prefixed with '@'.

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

The `@error` property is OPTIONAL. Its value MUST be an object. It can occur any where in a Mason document.

The error object can be extended with additional application specific properties and thus the error properties must be prefixed with '@'.

#### `@id`

#### `@message`

#### `@code`

#### `@messages`

#### `@details`

#### `@httpStatusCode`

#### `@links`

#### `@time`

