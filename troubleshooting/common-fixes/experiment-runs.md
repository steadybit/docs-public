---
title: Troubleshooting experiment runs
---

# Experiment runs

This page helps you when an experiment doesn't start, or when a run ends as FAILED, ERRORED, or CANCELED. Most cases you can fix yourself; the ones you can't are collected under [When should I ask my administrator?](#when-should-i-ask-my-administrator-and-what-should-i-send).

{% hint style="info" %}
For any failed or errored run, start the same way: click the step in the run view and expand the affected target. Its first line is the reason the agent or extension reported, and **Details** adds more context where there is any. If [SteadyBuddy](../../use-steadybit/steadybuddy/README.md#analyze-an-experiment-run) is enabled, you can also ask it to explain the run.
{% endhint %}

## Starting a run

### Why is the run button disabled?

Hover over the button — its tooltip names the reason:

* `There are validation errors in your experiment`: a step, variable, or required [property](../../use-steadybit/experiments/properties/README.md) (for example, a change ticket) is missing or invalid. The editor marks the affected steps and fields. A step marked `Action not allowed for this team` counts as well: your team may not use this action. Ask an administrator to allow it for the team, or remove the step.
* `You need to be a member of the team to run an experiment`: everyone can view all experiments, but only members of the experiment's team and administrators can run or edit it. Ask a team owner or an administrator to add you.
* `Running experiments is temporarily disallowed`: someone engaged the [emergency stop](../../use-steadybit/experiments/emergencyStop.md). Check **Current activities** in the navigation; once the stop is released, you can run again.
* `Environment is updating. Please wait for completion.`: the environment was just created or changed, and Steadybit is working out which targets belong to it. Wait a moment; if it doesn't clear, ask your administrator.
* `Please connect an agent to run experiments`: your organization only has sample data so far. An administrator needs to install an agent.
* `You've reached your maximum number of experiment runs`: your organization used up the runs its license includes. Ask your administrator.

![Run button disabled by a validation error in a step](../../.gitbook/assets/troubleshooting-run-run-button-disabled.png)

### Why does Steadybit say an experiment is already running?

By default, only one experiment runs at a time. If you start a run while another one is in progress, the **Running experiments in parallel** dialog lists the runs in the way and who started them:

* `There is already an experiment running.`: another experiment is running. You can start yours anyway, but make sure the two don't affect the same system — check with whoever started the other run.
* `... is already running.`: a run of this same experiment is still in progress. Another run may attack the same targets, so usually wait for the first one to finish, or cancel it.

[Schedules](../../use-steadybit/experiments/schedule/README.md) run in parallel with other experiments by default. They only wait for a run of the same experiment, unless the schedule allows that too.

![Dialog when another experiment is already running](../../.gitbook/assets/troubleshooting-run-parallel-dialog.png)

### Why can't my team run the experiment in this environment?

The error says `Your team is lacking permission for the environment.` or `You're missing permissions to run the following actions: ...`. Each team may only use the environments and actions an administrator allowed for it. Pick an environment your team has access to, or ask your administrator to allow the environment or actions.

## Runs that end right away

### Why did my run fail before the first step started?

If the run log says `Preflight check ... failed: <reason>`, a [preflight check](../../integrate-with-steadybit/preflightactions/preflight-actions.md) or [preflight webhook](../../integrate-with-steadybit/webhooks/preflight-webhooks.md) rejected the run. This is an intentional gate — for example, the change window is closed, the change ticket isn't approved, or there's an open incident. Read the reason, resolve it, and run again.

If the preflight check `errored` instead (for example, `Timeout, webhook didn't respond within ... seconds.`), the approval system couldn't be reached. Ask whoever owns that system.

![Preflight webhook rejecting a run](../../.gitbook/assets/troubleshooting-run-preflight-failed.png)

### Why does my step select no targets, or fewer than expected?

Open the step and look at the target preview. Common causes:

* The query doesn't match anything in the experiment's environment. Query by stable attributes such as labels, namespace, or deployment name rather than by IDs or pod names, which change on every restart.
* The environment doesn't contain the target. Your administrator defines which targets an environment includes.
* The blast radius is a small percentage of a few targets: the percentage is rounded, so 10% of 4 targets is 0.

When no targets match at run start, the run errors with `No matching targets.`

### Why did my step fail because its targets were gone?

The step fails with `All targets for this step were gone while executing the experiment`. This is a problem with the targets, not a finding about your system. The targets existed when the run started, but disappeared before the step ran — typically pods that Kubernetes rescheduled because of an earlier attack in the same experiment. The same applies to `Failed to get target container` with the detail `container not found`, or `Pod ... not found`. Run again; if it keeps happening, select the targets by a stable attribute (such as the deployment) instead of individual pods.

### Why did my run error because agents failed to connect?

The run says `Some agents failed to connect.` The agents that discovered your targets didn't get ready in time. The run lists the affected agents. Run again once; if it repeats, ask your administrator to check those agents.

## Failed and errored runs

### What's the difference between FAILED, ERRORED, and CANCELED?

* **FAILED**: your system didn't live up to your expectations — for example, an HTTP check missed its success rate, or fewer pods were ready than expected. This is usually the experiment doing its job: either you found a weak spot, or the check expects too much.
* **ERRORED**: something technical went wrong — the agent lost its connection, an extension was unreachable, or an attack conflicted with another one. It says nothing about the resilience of your system.
* **CANCELED**: a user or the emergency stop stopped the run, or Steadybit couldn't start it — for example, a scheduled run of an experiment with validation errors.

A step with **Continue on any failures / errors** enabled can fail or error without failing the run: if all other steps complete, the run ends as COMPLETED. See [run states](../../use-steadybit/experiments/run.md#states) for details.

### My run FAILED on the first try — is my system broken?

Not necessarily. First verify the check itself:

* HTTP check: `Success Rate (...) was below ...%`, and the details show how many requests succeeded. The **HTTP Responses** widget shows why individual requests failed: an unexpected status, a body constraint, or a too-slow response. Is the URL right, and is the threshold realistic without any attack?
* Kubernetes checks such as `... has 1 of desired 2 pods ready.` or `Timed out waiting for deployment ... to complete rollout`: is the duration long enough for your deployment to recover?
* Monitoring checks: does the query really match the monitor or metric you meant?

![Details of a failed pod count check](../../.gitbook/assets/troubleshooting-run-failed-step-details.png)

If the check is right, the failure is a finding. Fix the weakness, and run again to verify.

If SteadyBuddy is enabled, **Ask SteadyBuddy** on the run explains the failure: which check failed, the likely root cause, and what to do next.

![SteadyBuddy explaining a failed run](../../.gitbook/assets/troubleshooting-run-failed-run-analysis.png)

### Why did a step error because an attack is already active?

The step says `Attack ... currently active for ...` or `... is still being rolled back from a previous execution`. Another run is attacking the same target with the same action, or a previous run is still rolling back its attack. Wait a moment and run again. If two lanes of your own experiment attack the same target with the same action, change one of them.

![Details of a step that errored because of a conflicting attack](../../.gitbook/assets/troubleshooting-run-errored-step-details.png)

The same applies to network attacks: `running multiple network attacks at the same time on the same network namespace is not supported` means two network attacks hit the same network — for example, two containers in one pod share one. Combine them into one attack, or target only one of the containers.

### Why was my scheduled run canceled?

A scheduled run goes through the same checks as a manual one. If one fails, the run is canceled and the reason reads `The run was scheduled, but ...`, for example because the same experiment was still running, or the experiment has validation errors.

A scheduled run is checked as if a member of the experiment's team had started it. If the team may no longer use the experiment's environment or one of its actions, every scheduled run is canceled until an administrator allows them again or you change the experiment.

### My system is still degraded after the run stopped. What now?

Steadybit rolls back attacks when a run ends or is canceled, even when the agent loses its connection to the platform. Some attacks can't be rolled back by their nature: after `Stop Container`, for example, Kubernetes restarts the container. Check the run log to see which attacks ran. If a step says `The extension lost track of the attack`, the extension was most likely restarted during the attack and may not have rolled it back — check the target and tell your administrator. If in doubt, use the [emergency stop](../../use-steadybit/experiments/emergencyStop.md).

## Getting help

### When should I ask my administrator, and what should I send?

These errors come from the Steadybit installation, not from your experiment:

* `... is not available on this agent`, `the extension could not be reached`, or `the extension did not answer in time`: an extension is missing, down, or overloaded.
* `No agent available for action ...` or `The agent that discovered target ... does not support action ...`: the extension providing the action isn't installed where your targets run.
* `Agent disconnected unexpectedly.`, if it happens repeatedly.
* `Container is in a namespace disallowed for attacks`, or `Container is using host network` together with `This is disallowed by your system administrators.`: an administrator excluded these targets on purpose. Pick other targets, or ask whether the exclusion is still intended. If the host network message mentions `failOnHostNetwork = true` instead, it comes from the step's own **Fail on host network** setting, which you can change yourself.
* `operation not permitted`, `AccessDenied`, `forbidden`, or throttling errors in a step's details: the agent or extension lacks permissions in your infrastructure, such as Linux capabilities, AWS IAM, or Kubernetes RBAC.

Send the link to the run and copy the step's **Details** line. That's usually all your administrator needs. For problems in the installation itself, they can find help in the [agent](agents.md) and [extension](extensions.md) troubleshooting.
