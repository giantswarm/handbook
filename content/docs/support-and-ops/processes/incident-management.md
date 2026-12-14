---
title: "Incident management FAQ"
linkTitle: "Incident management"
description: "Answers to common questions about handling an incident, from the first page to the postmortem."
owner:
- https://github.com/orgs/giantswarm/teams/team-horizon
classification: public
---

This page answers questions that on-call engineers ask while they handle an incident. It doesn't repeat the full process. For that, read the [incident process](https://docs.giantswarm.io/support/incident-process/) in our public docs and follow the [P1 checklist runbook](https://intranet.giantswarm.io/docs/support-and-ops/runbooks/p1-debugging-checklist/) during an incident.

The formal description of the process, with its steps and roles, is [P1 incident management](https://intranet.giantswarm.io/docs/support-and-ops/processes/p1-incident-management/) in the Intranet.

## What are the P1 and P2 severities?

There are only two severities. A critical incident (P1) impairs a customer's production system. A routine incident (P2) is any other incident. It doesn't impact production and follows a simpler process.

## How does a P1 reach me?

A P1 starts in one of four ways:

- An alert from our monitoring points to an impacted production system.
- A customer's own alerting sends an alert to our PagerDuty through an integration.
- A customer sends an urgent email.
- A customer reports a problem in Slack.

The first three page the on-call engineer through PagerDuty.

If the page comes from an urgent email or a customer integration, incident.io creates the incident channel for you. The incident starts in `triage` and incident.io adds the people on call in PagerDuty to the channel. The first message in the channel holds the email or the alert.

If it comes from our own alert or from Slack, declare the incident yourself. Use the incident.io Slack shortcut on the alert or on the customer's message.

## What do I do first?

Follow the confirmation checks of the [P1 checklist runbook](https://intranet.giantswarm.io/docs/support-and-ops/runbooks/p1-debugging-checklist/). In short:

1. Acknowledge the page in PagerDuty.
2. Tell the customer that someone is on it. How depends on where the page came from. See the next question.
3. If the customer shared a call, join it.
4. Confirm that customer workloads are impacted. If they aren't, change the severity to P2 with `/inc update` and write a short summary of what you think is happening.
5. Escalate to bring in an incident coordinator. See [When should I escalate?](#when-should-i-escalate-and-how).

Start the investigation once the incident coordinator joins. From then on, the coordinator handles the communication with the customer.

## How does the customer know that someone picked it up?

Acknowledging the page in PagerDuty isn't enough. The customer doesn't see it.

- If the customer sent an urgent email, reply to that email and ask them to join Slack. The first message of the incident channel holds the email's details.
- If the page came from a customer integration, add a note to the PagerDuty incident. The integration sends notes back to the customer's tool. The incident's default instructions in PagerDuty say the same.

## Can Claude Code help me with a P1?

Yes. Run `/gs-sre:p1-process` from the `gs-sre` plugin of the [Giant Swarm Claude Code marketplace](https://github.com/giantswarm/claude-code). It walks you through the confirmation checks of the runbook one at a time. Once you give it the installation and the cluster, it runs the runbook's common checks in the background: cluster health, what paged on the installation lately, firing alerts, and API server, webhook, DNS and ingress signals. The results are often ready before you've confirmed the P1, and they help you decide.

The skill only reads. You still acknowledge the page, talk to the customer, change the severity and escalate yourself.

## What do the roles mean?

There are two roles:

- The incident coordinator drives the incident and talks to the customer.
- The operations engineer investigates and fixes the problem. There can be more than one.

A P1 needs both roles, so at least two people. A P2 doesn't need a coordinator. The operations engineer takes both roles.

See [Roles](https://docs.giantswarm.io/support/incident-process/#roles) in the public docs for more.

## How do I contact a customer?

Every incident channel gets a link to the customer's escalation matrix. It points to the customer's page in the Intranet, with the contacts to call in an emergency.

## When should I escalate, and how?

In a P1, the incident coordinator and the operations engineer decide together when they need someone else. In a P2, the operations engineer decides, based on the impact and on how well they know the problem.

To escalate, run `/inc escalate` in the incident channel, or press the escalate button. Then pick the team or the person in the `Who do you need?` field.

To call an incident coordinator, pick `incident_coordinators`.

## How do I silence an alert out of hours?

Silences are custom resources in the [silences repository](https://github.com/giantswarm/silences/). Copy an existing one and change the cluster and installation names. In the middle of the night, merge it without waiting for an approval. See [silence management](https://intranet.giantswarm.io/docs/support-and-ops/processes/silence-management/) for details.

## How should I raise the issues I find while debugging?

Every incident ends with a postmortem. Before you [create one](https://github.com/giantswarm/giantswarm/issues/new?assignees=&labels=postmortem%2C+team%2Fnull&template=operations-postmortem.md&title=), check that it doesn't exist yet. List the problems and suggestions you found in the postmortem. The owning team picks them up based on priority. You don't need a separate issue for each one.

## Further links

- [Incident process](https://docs.giantswarm.io/support/incident-process/) in the public docs
- [P1 checklist runbook](https://intranet.giantswarm.io/docs/support-and-ops/runbooks/p1-debugging-checklist/)
- [On-call process](https://intranet.giantswarm.io/docs/support-and-ops/processes/oncall/)
