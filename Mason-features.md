The simplest possible Mason document is a JSON object with nothing but raw API data. Such a document is indistinguishable from a plain JSON object API response except for the HTTP header "Content-Type" which should be set to application/vnd.mason+json:

```
200 OK
Content-Type:  application/vnd.mason+json

{
  // Classic API data
  "ID": 1,
  "Title": "Program crashes when pressing ctrl-p",
  "Description": "I pressed ctrl-p and, boom, it crashed.",
  "Severity": 5
}
```

## The @meta element

The simplest Mason element is probably the @meta element which conveys information to the client developers (and only them, not the end users!). The @meta element has a @title and a @description property for the purpose of describing the response to the client developers:

```
{
  // Classic API data
  "ID": 1,
  "Title": "Program crashes when pressing ctrl-p",
  "Description": "I pressed ctrl-p and, boom, it crashed.",
  "Severity": 5,

  // Additional Mason data
  "@meta": {
    "@title": "Issue",
    "@description": "This resource represents a single issue with its data and related actions."
  }
}
```

The @meta element may even contain links for the client developers - for instance to online documentation.

Here is a live example: http://mason-issue-tracker.azurewebsites.net/resource-common

## Links

The most well known hypermedia element is probably the link which represents a relationship between the current resource and another resource. The relationship between the two resources is assigned a name (relationship type) which is used by the client to locate the link. In Mason we combine both links and other hypermedia control elements into a single object and use the link relationship type as the indexer:

```
{
  // Classic API data
  "ID": 1,
  "Title": "Program crashes when pressing ctrl-p",
  "Description": "I pressed ctrl-p and, boom, it crashed.",
  "Severity": 5,

  // Mason meta data
  "@meta": {
    "@title": "Issue",
    "@description": "This resource represents a single issue with its data and related actions."
  },

  // Links - and other hypermedia control elements
  "@controls": {
    "self": {
      "href": "http://issue-tracker.org/mason-demo/issues/1"
    },
    "up": {
      "href": "http://issue-tracker.org/mason-demo/projects/1",
      "title": "Containing project"
  }
}
```

Here is a live example: http://mason-issue-tracker.azurewebsites.net/resource-common

Each entry in the @controls object holds only one link. If more (alternative) links are available for the same link relationship then these can be added as an array of link objects in the property "alt" of the original link object:

```
"@controls": {
  // Primary link for "contact"
  "contact": {
    "href": "...",
    "title": "Contact information",
    "type": "application/vnd.mason+json",

    // Alternate links for "contact"
    "alt": [
      {
        href: "...",
        "title": "Contact information (in vCard)",
        "type": "text/vcard"
      }
    ]
  }
}
```

The use of the "alt" property is an attempt to solve one of the debated features of [HAL](http://tools.ietf.org/html/draft-kelly-json-hal-06): links as either arrays or single objects. In HAL it is possible to represent links as either an array of links or a single link object. This has caused some debate because the client has to check for the type of the link element at runtime. With Mason's approach the client can safely decode links as objects, always, and if it is interested in alternate types of the link then it can check the "alt" property.

If you want to read more about why links are good then try this: http://soabits.blogspot.dk/2013/12/selling-benefits-of-hypermedia.html

## Minimized responses

Some of the Mason elements are only relevant for client developers exploring the API (for instance the @meta element). These elements can be removed by the server at runtime to reduce the size of the payload and thus save some bandwidth.

The recommended way of instructing the server to return a minimal response is to pass the value "representation=minimal" in the "Prefer" header.

## Namespaces and curies

Link relations (or rather "control names") are either simple well known names registered in the IANA link relation registry - or a URI (see http://tools.ietf.org/search/rfc5988#section-4.2). The use of URIs for additional link relations can cause some confusion because a link may have two URIs in it (the link relation and the target URI). To improve human readability of the format (and reduce the payload slightly) Mason introduces the concept of namespaces:

```
"@namespaces": {
  "is": {
    "name": "http://issue-tracker-reltypes.org/rels#"
  }
}
```

A namespace declaration couples a prefix ("is" in the above example) with a URI. This prefix can then be used in link relations followed by a colon and a "reference" to create a so called Curie (see http://www.w3.org/TR/2009/CR-curie-20090116/):

```
{
  "@namespaces": {
    "is": {
      "name": "http://issue-tracker-reltypes.org/rels#"
    }
  },

  "@controls": {
    // Curie link relation
    "is:attachments": {
      "href": "...",
      "title": "List of attachments"
    },
    // Non standard link relation
    "http://issue-tracker-reltypes.org/rels#attachments": {
      "href": "...",
      "title": "List of attachments"
    },
    // Standard, non curie, link relation
    "up": {
      "href": "...",
      "title": "Containing project"
  }
}
```

Curies are resolved to URIs by concatenation of the expanded URI and the reference.

## Link templates

Link templates declares templates for URLs in links. A link template can be expanded to a real URI based on one or more template variables as described in [RFC 6570 - URI Templates](http://tools.ietf.org/html/rfc6570):

```json
"@link-templates": {
  "is:issue-query": {
    "template": "http://issue-tracker.org/mason-demo/issues-query?text={text}&severity={severity}&project={pid}",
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

Here is a live example: http://mason-issue-tracker.cbrain.net/resource-common

The parameter list is optional, as it can be derived from the template syntax, and can be removed in minimal responses. The purpose of the parameter list is to guide client developers during the devlopment phase - the title and parameter descriptions are not intended for end users.

## Actions

Actions are for handling the write side of an API. An action defines a target URI, the action type and the HTTP method. The action type is *not* the same as a media type although the media type can be inferred from the action.

There are four different kinds of actions: 

- Empty (void) actions with no payload - often used together with the DELETE HTTP method.
- JSON actions for sending application/json data.
- JSON+Files actions for sending both JSON data and files in one request (using multipart/form-data).
- Binary actions for sending any kind of data.

Each action can link to an external (or perhaps internal) JSON schema for definition of the action payload. It can also supply a template with default values for the request. Both of these are useful for a generic client which may use them to generate a UI for exploring the service by client developers. These features are optional and can be removed in minimal responses.

Some formats, like for instance HAL, do not have actions and rely on links for describing targets of actions. This is in many cases enough for machine-to-machine communication where the client is hard coded with the knowledge of how to interact with such action URLs. The addition of actions does complicate matters slightly for clients, but in M2M scenarios there are though not much difference between links and actions: all the client has to do extra is to assign the HTTP method dynamically and check for the action type.

The use of actions in M2M scenarios takes away the technical coupling between the server and client. All the client needs to know is its payload and a action name (shared knowledge between server and client) - the rest is discovered at runtime by decoding the actions, fetching the HTTP method and encoding the payload as specified by the action type.

Here is an example of a action for adding a new project to an issue tracker. It is, as you can see, not very different from a simple link:

```json
"@actions": {
  "is:project-create": {
    "type": "json",
    "href": "http://issue-tracker.org/mason-demo/projects",
    "title": "Create new project",
    "schemaUrl": "http://issue-tracker.org/mason-demo/schemas/create-project"
    // Default method is POST
  }
}
```

Here is a live example: http://mason-issue-tracker.cbrain.net/resource-common

The action type JSON+Files defines an action that allows upload of binary data as files together with a JSON payload. It may for instance look like this example:

```json
"@actions": {
  "is:add-attachment": {
    "type": "json+files",
    "href": "http://issue-tracker.org/mason-demo/issues/1/attachments",
    "title": "Add new attachment to issue",
    "schemaUrl": "http://issue-tracker.org/mason-demo/schemas/create-attachment",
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

This instructs the client to:

- Encode the request as multipart/form-data (this is the standard for JSON+Files).
- Send the JSON data in the multipart file named "args" (as specified by the "jsonFile" property).
- Send the attachment as the multipart file named "attachment" (as specified in the "files" properties).

Here is a live example: http://mason-issue-tracker.cbrain.net/projects/1

## Error handling

Mason reserves the element @error for error information:

```
"@error": {
  "@id": "b2613385-a3b2-47b7-b336-a85ac405bc66",
  "@message": "There was a problem with one or more input values.",
  "@code": "INVALIDINPUT",
  "@messages": [
    "title should not be null, and empty string or consists only of white-space characters..\r\nParameternavn: title"
  ]
}
```

The `@id` value is a unique value (for instance a GUID) identifying this exact error. This can help locating the corresponding entries in logfiles. The `@message` value is an error message appropriate for displaying to the end users. Further messages for the end user can be listed in the `@messages`array.

Error elements may also contain links and detailed information to the client developers.

See http://soabits.blogspot.dk/2013/05/error-handling-considerations-and-best.html for some background on these choices.