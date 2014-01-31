**PLEASE DO NOT EDIT THIS AS IT WILL BE REPLACED FROM OTHER SOURCE**

Mason reserves the character '@' as a prefix for Mason property names. The prefix character is not used for all Mason properties - only for those that co-exists with properties from the basic payload data, like for instance @meta, @links and @error which can be mixed with API data. Other property names like "template" or "parameters" are only used in contexts where it is not allowed to mix data in, so these properties does not use the '@' prefix.

TO-DO
- Include examples!
- Define words like "client", "API", "resource", "response", "user agent", "payload", "root object" and so on. ("Mason document" might be a good candidate), "API data object"
- Clean up use of above words.
- About adding new properties (clients should ignore unknown properties)
- Is it "property", "object", "element" or something else when talking about a specific feature?
- Discus what it means to embed links, link templates and actions in nested objects.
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

One single link relation may have multiple links with different types. In this case the additional links are stored in the `alt` property as an array of additional link objects. The singular "top" link should be the link expected to be used most - the additional links can be seen as alternative links. This makes it simple for clients to access the most used link and if they are aware of possible alternatives then they can search the `alt` links for media type hints that fit their task at hand better.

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

The links object itself cannot be removed in minimized representations. Some of the link properties may although be removed as described below.

#### Properties 

##### `<rel-type>` (indexer)
Links are identified by their relationship type which is used as an indexer in the `@links` object.

##### `href`
This property is REQUIRED and MUST be a string value representing a valid URI. It contains the target URI of the link.

##### `title` (optional)
This property is OPTIONAL and MUST be a string value if present. It can safely be removed in minimized representations.

##### `type` (optional)
This property is OPTIONAL and MUST be a string value if present. It contains the expected media type of the target resource.

##### `alt` (optional)
This property is OPTIONAL and MUST be an array of link objects if present. It contains additional links for the same relation ship types. These links must have different `type` values.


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

The link-templates object itself cannot be removed in minimized representations. Some of the link-template properties may although be removed as described below.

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

Mason features a set of different action types with different payloads. It has "void" for actions without a payload, often used for DELETE operations, "json" for structured JSON data, "json+files" for upload of files plus structured JSON data and "any" for a payload of any media type.

An action object is not extendable and thus its property names need not be prefixed with '@'.

The actions object itself cannot be removed in minimized representations. Some of the action properties may although be removed as described below.


#### Action types

##### Action type `void`
Void actions are for use with HTTP methods that carries no payload - for instance DELETE or POST (but not restricted to these). Clients MUST respect the `href` and `method` properties when executing a void action and MUST NOT add any payload data to the action request.

**Example:**

```json
"@actions": {
  "is:delete-issue": {
    "type": "void",
    "href": "...",
    "method": "DELETE",
    "title": "Delete issue"
  }
}
```

##### Action type `json`
JSON actions are for sending structured JSON data when performing an action. Clients MUST respect the `href` and `method` properties when executing a JSON action. The payload MUST be of type "application/json".

The `template` property may contain any JSON value and the client is expected to use this template as the default value for its action request. **TODO**: MUST the client use the template or SHOULD the client use it? See GitHub issue #1.

The `schemaUrl`property is a reference to a schema which the client may use to validate the JSON data or create default data from when no `template` property is present. The schema can be any kind of schema language for JSON objects and clients should check the content type of the schema resource before blindly assuming it is [JSON schema](http://json-schema.org/).

**Example:**

```json
"@actions": {
  "is:project-create": {
    "type": "json",
    "href": "...",
    "title": "Create new project",
    "schemaUrl": "..."
  },
  "is:update-project": {
    "type": "json",
    "href": "...",
    "title": "Update project details",
    "template": {
        "Code": "SHOP",
        "Title": "Webshop",
        "Description": "All issues related to the webshop."
    }
  }
}
```

##### Action type `json-files`

**Example:**

```json
"@actions": {
  "is:add-issue": {
    "type": "json+files",
    "href": "...",
    "title": "Add new issue to project with optional attachment",
    "schemaUrl": "...",
    "jsonFile": "args",
    "files": [
        {
            "name": "attachment",
            "description": "Attachment for issue"
        }
    ]
  }
}
```

##### Action type `any`

**Example:**

```json
"@actions": {
  "is:update-attachment": {
    "type": "any",
    "href": "...",
    "method": "PUT",
    "title": "Update content of attachment."
  }
}
```

#### Properties

##### `<name>` (indexer)

##### `type`
This property is REQUIRED and MUST be a string value of either `void`, `json`, `json+files` or `any`.

##### `href`
This property is REQUIRED and MUST be a string value representing a valid URI. It defines the target of the action.

##### `method` (optional)
This property is OPTIONAL and MUST be a string value if present. It defines the HTTP method to use in the action.

Default method is POST if no `method`is specified.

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

The error object must not be removed in minimized representations.

#### Properties

##### `@message`

##### `@id` (optional)

##### `@code` (optional)

##### `@messages` (optional)

##### `@details` (optional)

##### `@httpStatusCode` (optional)

##### `@links` (optional)

##### `@time` (optional)

