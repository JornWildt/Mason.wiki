Mason is "work in progress" and does not yet have a settled specification. For now you will have to rely on the [feature list](https://github.com/JornWildt/Mason/wiki/Mason-features).

If you are interested in updates to the specification then please sign up to the [Mason mailing list](https://groups.google.com/d/forum/mason-media-type).

**PLEASE DO NOT EDIT THIS AS IT WILL BE REPLACED FROM OTHER SOURCE**

# WORK IN PROGRESS

Mason reserves the character '@' as a prefix for Mason property names. The prefix character is not used for all Mason properties - only for those that co-exists with properties from the basic payload data, like for instance @meta, @links and @error which can be mixed with API data. Other property names like "template" or "parameters" are only used in contexts where it is not allowed to mix data in, so these properties does not use the '@' prefix.

TO-DO
- Define words like "client", "API", "resource", "user agent", "payload" and so on.
- Clean up use of above words.
- Is it "property", "object", "element" or something else when talking about a specific feature?


## Reserved property names

This is the complete list of reserved property names and their semantics.

### `@meta`

The @meta object contains information targeted at the client developers exploring or debugging the API and as such it can safely be ignored in production.

The intention of the @meta information is to document and highlight details about the API and as such it should be handled specially by a generic Mason browser. Mason does not define how it should be handled though - that is left to the implementation of the client.

#### `@title`
Desccriptive title for the resource.

#### `@description`
Description of the resource.

#### `@links`
Links to other information that is relevant for client developers.


### `@namespaces`

#### `<prefix>` (indexer)

#### `name`


### `@links`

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
