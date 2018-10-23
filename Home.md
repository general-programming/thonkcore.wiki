Welcome to the thonkcore wiki!
This is just somewhere for me to plan out the API design.

# Communications Proxy Websocket

Path: /gateway  
Query parameters (question mark ? indicates optional):

name | type | valid values
---- | ---- | ------------
version? | `int` | 1 (default: 1)
format?  | `string` | json, plain

## Data types

* Basic types are JSON datatypes
* There are certain other sub-types:

type name | description
--------- | -----------
identifier| string; in the format "namespace:type:data"

### Identifiers

* Identifiers are used to represent various platform-specific entities.
* For example, "discord:user:810958129812758125" may be used to represent a specific Discord user
* In addition, "discord:connection:0" represents the primary connection to Discord, with "irc:connection:0" representing the primary connection to IRC... you get the idea.
* Namespace refers to the application or protocol being interfaced with; "irc", "discord", "http", etc.
* Type is a string representing some kind of entity or object; "user", "connection", "channel", "server", etc.
* Data's primitive type is determined by the namespace and type preceding. It may be anything, and should not need to be parsed by any thonk-based microservice that did not create it.

## Commands

Follow a request/response or request/ack format.
Client sends a command: `{"cmd": "get-user", "args": ["discord:80512580821581221589"]}`
Server responds: `{"type": "cmd-response", "data": { <response data> }}`

### Get Version

Retrieves the version of thonkcore which the server is running.

Request:
```json
{
  "cmd": "version",
  "args": []
}
```

Response:
```json
{
  "type": "cmd-response",
  "data": {
    "version": "0.1.0"
  }
}
```

## Plain mode

Alternative to JSON mode.
Plain mode works on a delimiter-based packet format described below.

### Plain mode format

Command structure:
```
c|command-name|arg1,arg2,arg3
```

Response structure:
```
r|key:value,key2:value with spaces,key3:"value w/ special characters ,|:;"
```

Event dispatch structure:
```
e|event-name|key:value,key2:value with spaces,key3:"value w/ special characters ,|:;"
```

# API v1

Base path: /api/v1

All POST bodies should be JSON-encoded.  
Most responses are JSON-encoded.