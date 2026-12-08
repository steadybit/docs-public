# API

The Steadybit API gives you programmatic access to the platform. Every feature available in the UI is also available via the API.

All API requests require an access token for authentication.

## Access tokens

To authenticate API requests, create an access token and pass it via the `Authorization` header in your request.

Access tokens can be managed in the UI under Settings → API access tokens.

![Management of API access tokens](../../.gitbook/assets/api-access-token-overview.png)

### Token types

Steadybit supports three token types:

**Team Tokens** are associated with one or more teams and can be used to access experiments and team-related operations within those teams. Admins and team owners can create team tokens.

**Wildcard Tokens** grant access to all teams the token creator is an owner of. Team ownerships are resolved dynamically at authentication time, so the token automatically reflects any future team changes. Admins and team owners can create wildcard tokens. A wildcard token created by an admin user grants access to **all** teams.

**Admin Tokens** grant access to platform management APIs (e.g., teams, environments, users). They are not associated with any team and can only be created by administrators.

Tokens are automatically invalidated if the conditions they were created under no longer hold. For example, if an administrator is changed to a normal user, their admin tokens are invalidated.

### Token expiration

Access tokens can have an optional expiration date. Once expired, a token can no longer be used for authentication. Tokens without an expiration date never expire.

### Rotating a token

Rotating a token gives it a new secret and keeps everything else. To avoid downtime, choose a grace period of up to 7 days: the previous secret keeps working while you switch your systems over. Without a grace period, it stops working immediately.

Rotate a token in the UI under Settings → API access tokens.

### Token permissions

Who can manage tokens depends on the token type:

| Action | Admin token | Team token and wildcard token                 |
|--------|-------------|-----------------------------------------------|
| Create | Admin only  | Admin or team owner (of all associated teams) |
| Delete | Admin only  | Admin or token creator                        |
| Rotate | Admin only  | Admin, token creator, or the token itself     |

### Creating a token via the UI

You can create a new access token in the UI under Settings → API access tokens.

![Add a new API access token](../../.gitbook/assets/api-access-token-create-new.png)

{% hint style="info" %}
The token value is shown only once at creation time. Make sure to save it in a safe place.
{% endhint %}

### Creating a token via the API

Access tokens can also be managed programmatically via the `/api/access-tokens/v2` endpoints.

```bash
curl -X 'POST' \
  'https://platform.steadybit.com/api/access-tokens/v2' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <admin-token>' \
  -d '{
  "name": "CI/CD access token",
  "type": "TEAM",
  "teams": [
    "ADM",
    "DEV"
  ],
  "expiresAt": "2027-01-01T00:00:00Z"
}'
```

### Rotating a token via the API

A token can rotate itself, so a pipeline can renew its own secret. The token id is the part of the token before the dot:

```bash
curl -X 'POST' \
  'https://platform.steadybit.com/api/access-tokens/v2/<token-id>/rotate?gracePeriod=24h' \
  -H 'accept: application/json' \
  -H 'Authorization: Bearer <token>'
```

The token keeps its expiration date unless you pass `expiresAt`, a date-time or `never`.

{% hint style="info" %}
`POST /api/access-tokens/v2/{id}/recreate` is deprecated and will be removed after August 2027. Use `rotate` instead.
{% endhint %}

Details on the access token API endpoints can be found in the specification linked from the [OpenAPI specification](#openapi-specification) section.

### Creating an admin token via internal API (on-prem)

On-premises customers can create admin tokens via an internal API. This is useful for automated provisioning of environments, teams, and templates.

{% hint style="warning" %}
Tokens created via the internal API are associated with an implicit "machine" user that cannot be removed or disabled.

Experiments scheduled with such a token will continue to execute even after the token is deleted. This differs from tokens associated with a regular user: if that user is removed or loses permissions, their scheduled experiments will fail.
{% endhint %}

**Via CLI**

Run the bundled script inside the platform container, for example with `kubectl exec <platform-pod> --` on Kubernetes
or `docker exec <platform-container>` on Docker:

```bash
/scripts/createAdminToken.sh -t <tenantKey> -n <name>
```

Example:

```bash
kubectl exec -n steadybit-platform <platform-pod> -- /scripts/createAdminToken.sh -t onprem -n AdminToken
Z8pChlF2*************
```

**Via HTTP API**

Inside the platform container, send the secret the platform writes to `/opt/steadybit/platform/data/admin-secret`
on every start in the `X-Steadybit-Admin-Secret` header:

```bash
curl \
  -H 'Content-Type: application/json' \
  -H "X-Steadybit-Admin-Secret: $(cat /opt/steadybit/platform/data/admin-secret)" \
  -X POST \
  -d '{"name":"'$NAME'","tenantKey":"'$TENANTKEY'"}' \
  http://localhost:9090/actuator/adminaccesstoken
```

{% hint style="info" %}
The endpoint only accepts requests from localhost that carry this secret, and answers all others with 403. Only the
platform's user inside the container can read the file, and its content changes on every restart, so read it right
before each call. If you set `STEADYBIT_PLATFORM_WORKING_DIR`, the file is `$STEADYBIT_PLATFORM_WORKING_DIR/data/admin-secret`.
{% endhint %}

{% hint style="warning" %}
If your automation can't read the file, you can turn the secret off with `STEADYBIT_MANAGEMENT_ADMIN_SECRET_REQUIRED=false`.
The endpoint then accepts every request from localhost, so we recommend also setting
`STEADYBIT_CONNECTIVITY_OUTGOING_DENY_PRIVATE_ADDRESSES=true`: without it, anyone who can create a webhook can point it
at `localhost:9090` and create an admin token. Webhooks to internal hosts keep working if you list them in
`STEADYBIT_CONNECTIVITY_OUTGOING_ALLOWED_PRIVATE_ADDRESSES`. Requests from other pods are refused either way.
{% endhint %}

## OpenAPI specification

We provide an [OpenAPI 3.0 Specification for the API](https://platform.steadybit.com/api/spec) as well as an [interactive documentation](https://platform.steadybit.com/api/swagger). In case you are using our on-prem variant you can access it at `http://<your-installation-url>/api/spec`.

### Requests and responses

All API requests require an access token, passed via the `Authorization` header in the standard bearer format `Authorization: Bearer <token>`. HTTP clients, API tools, and generated SDKs support this format out of the box.

{% hint style="info" %}
The legacy format `Authorization: accessToken <token>` is still supported, so existing scripts and pipelines keep working. On-prem installations running an older platform version accept only the legacy format.
{% endhint %}

Where applicable, request and response bodies are JSON or YAML, depending on the `Content-Type` and `Accept` headers you send. Success or failure of an API call is expressed via the HTTP status code.

#### Too many requests

API endpoints are rate-limited and may return the HTTP status code `429 - Too Many Requests`.

In this case, the `Retry-After` response header contains the number of seconds to wait before executing further requests, see [RFC 7231](https://www.rfc-editor.org/rfc/rfc7231.html#section-7.1.3). Furthermore, the response headers `RateLimit-Limit`, `RateLimit-Remaining` and `RateLimit-Reset`, as defined in the IETF draft [RateLimit Header Fields for HTTP](https://www.ietf.org/archive/id/draft-polli-ratelimit-headers-02.html), are returned containing more details.

```bash
curl \
 -v \
 -H "Authorization: Bearer <token>"\
 -H "Accept: application/json"\
 https://platform.steadybit.com/api/<endpoint>
[...]
< HTTP/1.1 429 Too Many Requests
< ratelimit-limit: 100;w=60
< ratelimit-remaining: 0
< ratelimit-reset: 46
< retry-after: 46
[...]
```

#### Concurrent updates

Experiments, experiment templates, teams, environments, services, service profiles, and webhook, Slack, and preflight integrations carry a `version` that increases with every change. Responses always include it, and an update returns the version it saved.

Sending the `version` in an update is optional:

* Without it, the update applies to the current state, and the last write wins.
* With it, the update is rejected with `409 Conflict` when the resource changed after you read that version. Read the resource again, apply your change to it, and send it with the new version.

Updating an experiment from its template, via `POST /api/experiments/templates/{id}/experiment-update/{key}`, accepts the experiment's `version` the same way.

```bash
curl \
  -i \
  -H 'Content-Type: application/json' \
  -H 'Authorization: accessToken <token>' \
  https://platform.steadybit.com/api/experiments/ADM-1 \
  --data '{"version": 3, "name": "Experiment API Test", "team": "ADM", "environment": "Global", "lanes": [{"steps": [{"type": "wait", "parameters": {"duration": "10s"}}]}]}'
```

### Example: Create experiment

This is how you can create an experiment. The example uses YAML; JSON is supported as well:

```bash
curl \
  -i \
  -H 'Content-Type: application/x-yaml' \
  -H 'Authorization: Bearer <token>' \
  https://platform.steadybit.com/api/experiments \
  --data '
---
name: Experiment API Test
team: ADM
environment: Global
lanes:
  - steps:
      - !<action>
        actionType: check:http
        parameters:
          method: "GET"
          url: "https://example.com"
          headers: []
          successRate: 100
          maxConcurrent: 5
          requestsPerSecond: 1
          duration: "10s"
          followRedirects: false
          readTimeout: "5s"
          connectTimeout: "5s"
          statusCode: "200-299"
'
```

The `Location` header of the response gives the URL of the newly created experiment:

```
location: https://platform.steadybit.com/api/experiments/ADM-1
```

### Example: Run experiment

You can then run the experiment:

```bash
curl \
  -i \
  -X POST \
  -H 'Authorization: Bearer <token>' \
  https://platform.steadybit.com/api/experiments/ADM-1/execute
```

While the experiment is already running, the response is the run in progress rather than a new one. Both a new run and a run returned this way answer with `201`; compare the `executionId` of the response to tell them apart.

### Example: Run an experiment again

To start another run of an experiment that is already running, pass `allowRunningAgain=true` together with an `Idempotency-Key` header, any unique value such as a UUID, up to 255 characters:

```bash
curl \
  -i \
  -X POST \
  -H 'Authorization: Bearer <token>' \
  -H "Idempotency-Key: $(uuidgen)" \
  'https://platform.steadybit.com/api/experiments/ADM-1/execute?allowRunningAgain=true'
```

The key makes the request safe to retry: while the run started with it is in progress, sending the same request with the same key returns that run instead of starting another one. Use a new key for every run you want to start. Without the key, a request with `allowRunningAgain=true` is rejected with `400`.

`allowRunningAgain` only concerns runs of the same experiment. While another experiment is running, the request is still refused with `422` unless `allowParallel=true` is set as well. The same parameters work for `POST /api/experiments/execute` and `POST /api/experiments/templates/{id}/experiment-execute`, which save an experiment and run it.

### Create a Go client with oapi-codegen

In case you want to [generate the structs](https://github.com/oapi-codegen/oapi-codegen), you should add this parameter to your configuration file:

```yaml
compatibility:
  circular-reference-limit: 11
```

Here is an example configuration to generate a Go client with net/http:

```yaml
package: api
generate:
  std-http-server: true
  models: true
output: gen.go
compatibility:
  circular-reference-limit: 11
```

And then in your Go file:

```go
//go:generate go run github.com/oapi-codegen/oapi-codegen/v2/cmd/oapi-codegen --config=config.yaml https://platform.steadybit.com/api/spec
```
