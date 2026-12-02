---
title: Set up agents
navTitle: Set up agents
---

# Install agent and extensions

This guide helps you with the initial setup of Steadybit by installing an agent and useful extensions.

In case something is not working out for you, [let us help you](https://www.steadybit.com/contact)!

## Prerequisites

* You have already signed up for an account [on our website](https://signup.steadybit.com/)
* You are able to log in to the [Steadybit SaaS platform](https://platform.steadybit.com/)

## Step 1 - Install agent and extensions

Our agent is the communication channel into your environment.
The agent is connected to various extensions that continuously discover and deliver target data to the platform and help you create targeted experiments based on data that is always up-to-date.
Therefore, it is necessary that you deploy the agents and extensions to the locations in which you want to perform chaos engineering experiments.

{% hint style="info" %}
Without agents, there is no connection to your environment.
And without extensions, there is no discovery data and thus no experiments are possible.
{% endhint %}

We offer our agents and extensions for different platforms and have made the installation as easy as possible for you.
You can find the different installation scripts directly in our platform after logging in.

Simply copy the script matching your technology and run it in the environment you want to experiment in.

![Steadybit Onboarding - Setup Scripts](set-up-agents-step1.png)

> If you need a demo application to play around with, you can [deploy our shopping demo into a minikube or AWS EKS cluster](../deploy-example-application/).

Once an agent is rolled out, it connects to the platform and appears at the bottom of the page.
This may take a few minutes.
Afterwards, you are able to continue to the next step.

## Step 2 - Let Steadybit discover your system

Now, the agent and extensions are busy discovering your system to give you an overview of what has been found.

![Steadybit Onboarding - System Discovery](set-up-agents-step2.png)

## Step 3 - Install more extensions (optional)

Are you missing support for further technologies? That's why Steadybit supports extensions! Extensions enable you to make Steadybit your own – either by using an official or open source extension or by writing your own! Learn more about extensions in our [dedicated documentation](../../integrate-with-steadybit/extensions/).

![Steadybit Onboarding - Add Extensions](set-up-agents-step3.png)

## Step 4 - Start using Steadybit!

That's it!
You are welcomed by our Dashboard, and you are ready to take off by [designing and running your first chaos engineering experiment](../run-experiment/).

![Steadybit Dashboard](set-up-agents-step4.png)
