# Relay

Forwards each HTTP request it receives to the first upstream that answers. It needs nothing but network
access to its upstreams; put it behind the gateway like any other service.

## Options

| Option | Required | Meaning |
|---|---|---|
| `ListeningPort` | yes | The port it listens on. |
| `Upstreams` | yes | Where to forward to, tried in order. |
| `TimeoutSeconds` | no | Seconds to wait on one upstream. Defaults to 10. |
| `LogLevel` | no | `Debug`, `Information`, `Warning` or `Error`. Defaults to `Information`. |

## Supplied by Pondhawk One

`GatewayTokenSigningKey` comes from the mission. Do not set it here; a value here is overridden.

## Example

```json
{
    "ListeningPort": 8080,
    "Upstreams": [
        { "Name": "primary", "Url": "https://orders.internal:5001" },
        { "Name": "fallback", "Url": "https://orders-dr.internal:5001" }
    ],
    "TimeoutSeconds": 5,
    "LogLevel": "Warning"
}
```

## How options work together

`TimeoutSeconds` applies to each upstream in turn, so the longest a request can wait is
`TimeoutSeconds` times the number of `Upstreams`. Keep that total below the gateway's own timeout, or
the gateway gives up first and the caller sees its error rather than the relay's.

## Worth knowing

- An upstream's `Url` must be absolute. A relative one fails at startup with "Invalid URI".
- On a development machine, `http` upstreams work; elsewhere the relay refuses them and logs which.
- Set `LogLevel` to `Debug` only while investigating: it logs every attempt, and a busy relay fills its
  log quickly.
