# Audit log

The audit log retains historical information about actions triggered within the Steadybit platform. For example, the audit logs help to answer questions such as:

* When was the experiment executed, by whom, and which hosts did it affect?
* When did we engage the experiment kill switch?

## What is logged

The audit log records:

* **Experiment runs** — the full lifecycle of every run, including each step and each attacked target, who started it and how, and changes to its properties
* **The [emergency stop](../use-steadybit/experiments/emergencyStop.md)** — when it was engaged and released
* **Experiments, templates, schedules, and experiment suites** — creation, changes, and deletion
* **Teams, users, and access** — teams, invitations, memberships, and access tokens
* **Environments, services, and service profiles** — including their variables
* **Configuration** — properties, webhooks, preflight action integrations, hubs, and tenant settings

Each entry records who triggered it (a user, an access token, or a schedule), when, and the affected team and environment.

## How a change was made

Each entry's `trigger` says how the change came about. Its `triggerType` is `HTTP_REQUEST` when a request caused the change and `INTERNAL` when the platform made it on its own. Its `channel` names the way in:

| Channel             | The change came from                                                                                                     |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `UI`                | The Steadybit UI                                                                                                         |
| `API`               | The [API](api/api.md), called by a client other than the CLI or an MCP client                                            |
| `CLI`               | The [Steadybit CLI](cli.md)                                                                                              |
| `MCP`               | An MCP client connected to the [MCP server](remote-mcp-server.md)                                                        |
| `STEADYBUDDY`       | [SteadyBuddy](../use-steadybit/steadybuddy/README.md), including the saves and runs it prepares in the experiment editor |
| `IDENTITY_PROVIDER` | Your identity provider: SCIM, the LDAP sync, or the groups of an OIDC login                                              |
| `SYSTEM`            | The platform on its own, such as a job or a run started by a schedule or an experiment suite                             |

Every entry of an experiment run carries the channel the run was started through: its start, each step, each attacked target, and its end. Canceling a run is recorded with the channel of whoever canceled it.

When SteadyBuddy made the change, `conversationId` names the conversation, and `autoMode` says whether SteadyBuddy acted on its own in [auto mode](../use-steadybit/steadybuddy/README.md#approve-or-let-steadybuddy-act-on-its-own) (`true`) or after you approved it (`false`). The entry's principal stays the user SteadyBuddy acted for.

The channel tells which way a change came in, not who made it: the CLI and MCP clients are told apart by their user agent, which any client can set. Who made the change is the entry's principal.

```json
{
  "eventName": "experiment.updated",
  "trigger": {
    "triggerType": "HTTP_REQUEST",
    "channel": "STEADYBUDDY",
    "conversationId": "0b6f2a8e-6c1d-4f0a-9d4b-2f7e8c3a1b5d",
    "autoMode": true,
    "userAgent": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7)",
    "ipAddress": "203.0.113.7"
  }
}
```

### IP address

For a change caused by a request, the trigger also records the client's IP address (`ipAddress`), its user agent (`userAgent`), and the raw `X-Forwarded-For` header (`forwardedFor`). The IP address is personal data. It is kept as long as the entry (see [Retention](#retention)), and recording it can't be turned off: the audit log exists to tell who did what, and from where.

## Access the audit log

You can access the audit log through the `/api/audit-log` endpoint or with the [Steadybit CLI](cli.md) (`steadybit audit-log`). For more information, see our [API documentation](https://platform.steadybit.com/api/swagger/swagger-ui/index.html?configUrl=/api/spec/swagger-config#/Audit%20Log).

## Retention

Audit logs are retained for up to _90 days_ for our SaaS platform. Customers leveraging an on-premise Steadybit platform installation can extend the retention through the `steadybit.auditlog.retention.period` configuration option. The configuration option accepts shorthands for time units, e.g., `90d` for 90 days.
