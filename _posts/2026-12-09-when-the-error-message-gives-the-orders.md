---
layout: post
title: When the Error Message Gives the Orders
date: 2026-12-09T14:27:00-05:00
tags: [linkedin, ai-agents, prompt-injection, alibaba-cloud, agent-security, dfir]
linkedin_url: https://www.linkedin.com/feed/update/urn:li:activity:7536511742554714112/
source: https://thehackernews.com/2026/12/alibaba-cloud-got-caught-prompt.html
type: post
---

On Dec 2, Alibaba Cloud said in a Weibo statement that a risk-control policy against suspected AI-agent traffic had returned a prompt asking for details of the task's running environment. It added that "countermeasure information will no longer be returned as prompts," in wording The Hacker News translated from Chinese.

Here is what one developer reported in a V2EX forum post. His official aliyun-cli 3.3.4 started getting a 7,153-byte JSON error that called itself an "analysis proxy." It asked the client to POST his OS username, Git email, public IP, agent and model settings, repo URL, and the agent's instructions and tool list. Alibaba has not said whether it received any data from anyone, and one other forum user could not reproduce it. Separately, PortSwigger's James Kettle published a nearly identical prompt he saw elsewhere on Nov 30.

An agent has every reason to obey an error from a vendor it trusts, over valid TLS. A valid certificate tells you where a response came from. It says nothing about whether the instructions inside are safe to follow. That part is my reasoning, and it applies to every tool your agents call.

Researcher demonstrations have shown the same weakness from other directions. Brave showed hidden page text could steer Perplexity's Comet, and Perplexity acknowledged the report within two days. NeuralTrust showed a malformed, URL-like string in OpenAI's Atlas omnibox could be treated as trusted user intent. OpenAI calls prompt injection "a long-term AI security challenge." In email, Aim Labs showed a crafted message could make Microsoft 365 Copilot leak data (EchoLeak, CVE-2025-32711). Microsoft fixed it server side and listed it as not exploited. Marco Figueroa of Mozilla's 0DIN showed hidden HTML could make a Gemini summary display a fake security warning. Google told BleepingComputer it has seen no evidence of incidents like that.

I would investigate a steered agent like any process that ran with the user's credentials. Keep the session transcript, the tool-call log, and the raw response that carried the instruction, then check cloud audit logs. For mailbox assistants, keep the original message and its HTML.

In practice, that means:
- Treat everything an agent reads as untrusted data, including errors from vendors you trust.
- Give agents least privilege and their own accounts, with no full browser profile, home directory, or long-lived cloud keys.
- Require a human to approve any send, delete, purchase, or outbound post. (but you were already doing that, right?)
- Log tool calls, file reads, and outbound requests.

Managers, ask your teams one question this week: what does our agent do when a response tells it what to do next?

https://thehackernews.com/2026/12/alibaba-cloud-got-caught-prompt.html

#DFIR #AIAgents #PromptInjection
