---
title: Troubleshooting experiment runs
---

# Experiment runs

This page helps you when an experiment doesn't start, or when a run ends as FAILED, ERRORED, or CANCELED. Most cases you can fix yourself; the ones you can't are collected under [When should I ask my administrator?](#when-should-i-ask-my-administrator-and-what-should-i-send).

| Symptom                                  | Likely cause                                                                        | What to do                                                                                     |
|------------------------------------------|-------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|
| Run button disabled                      | Validation errors, you're not in the team, the action isn't allowed, emergency stop | Read the button's tooltip and fix the flagged step, property, or permission                    |
| Run doesn't start, experiment is running | This or another experiment is already running                                       | Wait, cancel the other run, or confirm running in parallel                                     |
| Run ends immediately (preflight)         | An approval system said no, e.g. change window closed or ticket not approved        | Read the reason on the run, get the approval, and run again                                    |
| 0 targets, or fewer than expected        | Query doesn't match, environment too narrow, or a small percentage rounds to 0      | Check the target preview in the step; query by labels or namespace, not IDs                    |
| FAILED                                   | A check didn't pass: a real weak spot, or the check itself is wrong                 | Verify the check against your monitoring; if it's right, it's a finding                        |
| ERRORED                                  | Technical problem: agent, extension, or a conflict with another attack              | Read the step's details; re-run for conflicts, ask your administrator for agents or extensions |

{% hint style="info" %}
For any red run, start the same way: click the step in the run view and expand it. The **Details** line holds the actual reason reported by the agent or extension. If [SteadyBuddy](../../use-steadybit/steadybuddy/README.md#analyze-an-experiment-run) is enabled, you can also ask it to explain the run.
{% endhint %}

## Starting a run

### Why is the run button disabled?

Hover over the button — its tooltip names the reason:

* `There are validation errors in your experiment`: a step, variable, or required [property](../../use-steadybit/experiments/properties/README.md) (for example, a change ticket) is missing or invalid. The editor marks the affected steps and fields.
* `You need to be a member of the team to run an experiment`: everyone can view all experiments, but only members of the experiment's team can run or edit it. Ask a team owner or an administrator to add you.
* `Action not allowed for this team`, shown on a step: your team may not use this action. Ask an administrator to allow it for the team, or remove the step.
* `Running experiments is temporarily disallowed`: someone engaged the [emergency stop](../../use-steadybit/experiments/emergencyStop.md). Check **Current activities** in the navigation; once the stop is released, you can run again.
* `Environment is updating. Please wait for completion.`: the experiment's environment was just changed and its targets are being reassigned. Wait a moment.
* `Please connect an agent to run experiments`: your organization only has sample data so far. An administrator needs to install an agent.

### Why does Steadybit say an experiment is already running?

By default, only one experiment runs at a time. You see one of these:

* `Experiment ... is already running.`: a run of this same experiment is still in progress. Wait for it to finish, or cancel it.
* The **Running experiments in parallel** dialog: another experiment is running. Confirm to start yours anyway, but make sure the two don't affect the same system.

For [schedules](../../use-steadybit/experiments/schedule/README.md), the same rule applies, unless the schedule allows parallel runs.

### Why can't my team run the experiment in this environment?

The error says `Your team is lacking permission for the environment.` or `You're missing permissions to run the following actions: ...`. Each team may only use the environments and actions an administrator allowed for it. Pick an environment your team has access to, or ask your administrator to allow the environment or actions.

## Runs that end right away

### Why did my run fail before the first step started?

If the run log says `Preflight check ... failed: <reason>`, a [preflight check](../../integrate-with-steadybit/preflightactions/preflight-actions.md) or [preflight webhook](../../integrate-with-steadybit/webhooks/preflight-webhooks.md) rejected the run. This is an intentional gate — for example, the change window is closed, the change ticket isn't approved, or there's an open incident. Read the reason, resolve it, and run again.

If the preflight check `errored` instead (for example, `Timeout, webhook didn't respond within ... seconds.`), the approval system couldn't be reached. Ask whoever owns that system.

### Why does my step select no targets, or fewer than expected?

Open the step and look at the target preview. Common causes:

* The query doesn't match anything in the experiment's environment. Query by stable attributes such as labels, namespace, or deployment name rather than by IDs or pod names, which change on every restart.
* The environment doesn't contain the target. Your administrator defines which targets an environment includes.
* The blast radius is a small percentage of a few targets: the percentage is rounded, so 10% of 4 targets is 0.

When no targets match at run start, the run errors with `No matching targets.`

### Why did my step error because its targets were gone?

The step says `All targets for this step were gone while executing the experiment`. The targets existed when the run started, but disappeared before the step ran — typically pods that Kubernetes rescheduled because of an earlier attack in the same experiment. The same applies to `Failed to get target container` with the detail `container not found`, or `Pod ... not found`. Run again; if it keeps happening, select the targets by a stable attribute (such as the deployment) instead of individual pods.

### Why did my run error because agents failed to connect?

The run says `Some agents failed to connect.` The agents that discovered your targets didn't get ready in time. The run lists the affected agents. Run again once; if it repeats, ask your administrator to check those agents.

## Failed and errored runs

### What's the difference between FAILED, ERRORED, and CANCELED?

* **FAILED**: a check said no — for example, an HTTP check missed its success rate, or fewer pods were ready than expected. This is usually the experiment doing its job: you found a weak spot, or the check itself is wrong.
* **ERRORED**: something technical went wrong — the agent lost its connection, an extension was unreachable, or an attack conflicted with another one. It says nothing about the resilience of your system.
* **CANCELED**: a user, the emergency stop, or Steadybit stopped the run, for example because a check before the start didn't pass.

Steps with **Continue on any failures or errors** enabled don't change the run's state. See [run states](../../use-steadybit/experiments/run.md#states) for details.

### My run FAILED on the first try — is my system broken?

Not necessarily. First verify the check itself:

* HTTP check: `Success Rate (...) was below ...%` tells you how many requests passed. The HTTP call widget shows why individual requests failed: an unexpected status, a body constraint, or a too-slow response. Is the URL right, and is the threshold realistic without any attack?
* Kubernetes checks such as `... has 1 of desired 2 pods ready.` or `Timed out waiting for deployment ... to complete rollout`: is the duration long enough for your deployment to recover?
* Monitoring checks: does the query really match the monitor or metric you meant?

If the check is right, the failure is a finding. Fix the weakness, and run again to verify.

### Why did a step error because an attack is already active?

The step says `Attack ... currently active for ...` or `... is still being rolled back from a previous execution`. Another run is attacking the same target with the same action, or a previous run is still rolling back its attack. Wait a moment and run again. If two lanes of your own experiment attack the same target with the same action, change one of them.

The same applies to network attacks: `running multiple network attacks at the same time on the same network namespace is not supported` means two network attacks hit the same network — for example, two containers in one pod share one. Combine them into one attack, or target only one of the containers.

### Why was my scheduled run canceled?

A scheduled run goes through the same checks as a manual one. If one fails, the run is canceled and the reason starts with `The run was scheduled, but`, for example because another experiment was running, or the experiment has validation errors.

A schedule runs on behalf of the person who last saved it. If that person left the team, the run is canceled for missing permissions — open the schedule and save it again as a current team member.

### My system is still degraded after the run stopped. What now?

Steadybit rolls back attacks when a run ends or is canceled, even when the agent loses its connection to the platform. Some attacks can't be rolled back by their nature: after `Stop Container`, for example, Kubernetes recreates the pod. Check the run log to see which attacks ran. If a step says `The extension lost track of the attack`, the extension restarted during the attack and couldn't roll it back — check the target and tell your administrator. If in doubt, use the [emergency stop](../../use-steadybit/experiments/emergencyStop.md).

## Getting help

### When should I ask my administrator, and what should I send?

These errors come from the Steadybit installation, not from your experiment:

* `... is not available on this agent`, `the extension could not be reached`, or `the extension did not answer in time`: an extension is missing, down, or overloaded.
* `No agent available for action ...` or `The agent that discovered target ... does not support action ...`: the extension providing the action isn't installed where your targets run.
* `Agent disconnected unexpectedly.` repeatedly.
* `Container is in a namespace disallowed for attacks` or `Container is using host network`: an administrator excluded these targets on purpose. Pick other targets, or ask whether the exclusion is still intended.
* `operation not permitted`, `AccessDenied`, `forbidden`, or throttling errors in a step's details: the agent or extension lacks permissions in your infrastructure, such as Linux capabilities, AWS IAM, or Kubernetes RBAC.

Send the link to the run and copy the step's **Details** line. That's usually all your administrator needs. For problems in the installation itself, they can find help in the [agent](agents.md) and [extension](extensions.md) troubleshooting.
