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
- Define minimizing


## Reserved property names

This is the complete list of reserved property names and their semantics.


### `@meta`

The `@meta` property is OPTIONAL and MUST be an object value if present. It is not restricted to the root object and may occur in any nested data object.

The meta object contains information targeted at the client developers exploring or debugging the API. The intention of the meta information is to document and highlight details about the API but it is not restricted to this use.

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

The meta object can safely be removed in minimized representations. Clients can safely ignore it if present.

#### Properties

##### `@title` (optional)
This property is OPTIONAL and MUST be a string value if present. It contains a descriptive title.

##### `@description` (optional)
This property is OPTIONAL and MUST be a string value if present. It contains descriptive text.

##### `@links` (optional)
This property is OPTIONAL and MUST be an object with links if present. It defines links to other resources - for instance API documentation or terms of service.


### `@namespaces`

The `@namespaces` property is OPTIONAL and MUST be an object value if present. It can only occur in the root object since Mason does not support nested namespace declarations.

The namespaces object contains a set of namespace objects indexed by their namespace prefix. Each namespace object defines the namespace URI using the property `name`.

Namespaces are used to expand curies in link relations, link templates and action names.

The namespace object is not extendable and thus its property names need not be prefixed with '@'.

**Example**:

```json
"@namespaces": {
  "is": {
    "name": "http://issue-tracker-reltypes.org/rels#"
  }
}
```

The namespace object must not be removed in minimized representations. Clients must respect the rules for managing namespaces and curies.

#### Properties

##### `<prefix>` (indexer)
Property names define namespace prefix.

##### `name`
This property is REQUIRED and MUST be a string value. It contains the URI for the namespace.


### `@links`

The `@links` property is OPTIONAL and it MUST be an object value if present. It is not restricted to the root object and may occur in any nested data object.

Links represents a relationship between one resource and another as described in [RFC 5988 Web Linking](http://tools.ietf.org/search/rfc5988). The relationship between the two resources is assigned a name (relationship type) which is used by the client to locate the link in the Mason document.

The link object contains a set of link objects indexed by their relationship type. The relationship type can either be a simple predefined token from the [IANA relationship registry](http://www.iana.org/assignments/link-relations/link-relations.xhtml), a curie or a complete URI.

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

The links object itself cannot be removed in minimized representations. Some of the link properties may although as described below.

#### Properties 

##### `<rel-type>` (indexer)
Links are identified by their relationship type which is used as an indexer in the `@links` object.

##### `href`
This property is REQUIRED and MUST be a string value. It contains the target URI of the link.

##### `title` (optional)
This property is OPTIONAL and MUST be a string value if present. It can safely be removed in minimized representations.

##### `type` (optional)
This property is OPTIONAL and MUST be a string value if present. It contains the expected media type of the target resource.

##### `alt` (optional)
This property is OPTIONAL and MUST be an array of link objects if present.


### `@link-templates`

The `@link-templates` property is OPTIONAL and MUST be an object if present. It is not restricted to the root object and may occur in any nested data object.

The link-templates object contains a set of link-template objects indexed by their name.

A link template object is not extendable and thus its property names need not be prefixed with '@'.


**Example:**

```json
"@link-templates": {
  "is:issue-query": {
    "template": "http://.../issues-query?text={text}&severity={severity}&project={pid}",
    "title": "Search for issues",
    "description": "This is a simple search that do not check attachments.",
    "parameters": [
      {
        "name": "text",
        "description": "Substring search for text in title and description"
      },
      {
        "name": "severity",
        "description": "Issue severity (exact value, 1..5)"
      },
      {
        "name": "pid",
        "description": "Project ID"
      }
    ]
  }
}
```

The link-templates object itself cannot be removed in minimized representations. Some of the link-template properties may although as described below.

#### Properties

##### `<name>` (indexer)

##### `template`

##### `title` (optional)

##### `description` (optional)

##### `parameters` (optional)

##### `parameters[].name`

##### `parameters[].description` (optional)


### `@actions`

The `@actions` property is OPTIONAL and MUST be an object if present. It is not restricted to the root object and may occur in any nested data object.

Action types
- void
- json
- json-files
- file

An action object is not extendable and thus its property names need not be prefixed with '@'.

**Example:**

```json
"@actions": {
  "is:project-create": {
    "type": "json",
    "href": "http://issue-tracker.org/mason-demo/projects",
    "title": "Create new project",
    "schemaUrl": "http://issue-tracker.org/mason-demo/schemas/create-project"
  }
}
```

#### Properties

##### `<name>` (indexer)

##### `type`

##### `href`

##### `title` (optional)

##### `description` (optional)

##### `schemaUrl` (optional)

##### `template` (optional)

##### `jsonFile` (optional)

##### `files` (optional)

##### `files[].name`

##### `files[].description` (optional)


### `@error`

The `@error` property is OPTIONAL and MUST be an object if present. It can only be present in the root object.

The error object can be extended with additional application specific properties and thus the error properties must be prefixed with '@'.

**Example:**

```json
"@error": {
  "@id": "b2613385-a3b2-47b7-b336-a85ac405bc66",
  "@message": "There was a problem with one or more input values.",
  "@code": "INVALIDINPUT",
  "@messages": [
    "title should not be null, and empty string or consists only of white-space characters..\r\nParameternavn: title"
  ]
}
```

#### Properties

##### `@message`

##### `@id` (optional)

##### `@code` (optional)

##### `@messages` (optional)

##### `@details` (optional)

##### `@httpStatusCode` (optional)

##### `@links` (optional)

##### `@time` (optional)

