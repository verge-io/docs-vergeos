---
title: "Use the assistant"
description: "Ask the optional VSM assistant questions about your fleet; it uses the same data and permissions as the rest of VSM."
semantic_keywords:
  - "VSM assistant chat panel"
  - "VSM ask fleet questions AI"
  - "VSM assistant permissions data"
use_cases:
  - ask_fleet_questions
  - open_chat_panel
  - resize_chat_panel
tags:
  - vsm
  - assistant
  - chat
  - ai
  - fleet-questions
categories:
  - VSM
  - Operations
---

# Use the assistant

The assistant answers questions about your fleet using the same data and permissions as the rest of VSM. It is optional; every page works without it. A platform administrator must first [configure an AI provider](../../automate-protect-and-extend/private-ai/ai-provider.md).

**Applies to:** Both

Select the chat icon at the upper right. The assistant can answer questions through VSM tools, for example:

- “Which Systems are degraded?”
- “Show inventory that is stale.”
- “Summarize fleet posture.”

The panel resumes your most recent conversation. Contextual links can prefill a draft naming the current System or resource, but do not send it automatically.

On a desktop browser, drag the panel's left edge to resize it, or focus the **Resize chat panel** handle and use the arrow keys. Home sets the minimum width and End the maximum. The panel can be 320 pixels wide up to 60% of the window, and your browser remembers the last width. On a phone-sized screen, the panel uses the full width and cannot be resized.

Select **Open fullscreen chat** to give the same conversation the full content area while the top navigation stays available. To return to side-panel mode, select **Back to page**, press Escape, or navigate to another VSM page. Fullscreen is not remembered after you leave it. When the panel is not in fullscreen mode, Escape closes it.

A link in an answer that points to a VSM page opens in the same window and keeps the current conversation selected. A link to another website opens in a new browser tab. A link that looks like a VSM path but cannot be resolved safely appears as plain text.

The assistant has no separate authority. Every tool call goes through the VSM API, and your RBAC scope is resolved again for each call. A mutating suggestion still produces the same action request, exact preview, and typed confirmation used by native pages.

Good prompts include the scope, time, and desired evidence:

```text
For production Systems in the east region over the last 24 hours, summarize
critical service alerts and cite the affected Systems and freshness.
```

Do not paste passwords, API keys, private customer data, or other secrets into the assistant. Verify important answers through the linked native evidence.
