---
title: Building a Decision-Powered .NET Agent with Microsoft Agent Framework and Microsoft Foundry
slug: decision-powered-dotnet-agent
summary: Build predictable AI decision workflows in .NET using Microsoft-Decision-1.1, strongly typed results, Microsoft Agent Framework, and Microsoft Foundry.
publishDate: 2026-12-04
tags: [dotnet, csharp, ai, agents, microsoft-agent-framework, microsoft-foundry, azure, software-architecture]
draft: false
---

Not every AI agent needs a conversational LLM. In many business scenarios, an agent simply needs to make decisions based on input data and return structured results. Microsoft demonstrates how to implement this approach within the .NET ecosystem.

🔹 **Microsoft-Decision-1.1** — a specialized model for classification, option selection, and scoring, supporting text and image inputs.

🔹 **Use case** — automated customer support ticket routing based on AI-driven classification.

🔹 **Microsoft Agent Framework** — custom `AIAgent` implementation without `IChatClient` or a conversational LLM.

🔹 **Strongly typed output** — C# records containing classification results, confidence scores, and probability distributions.

🔹 **Predictable responses** — C#-controlled serialization instead of LLM-generated JSON.

🔹 **Microsoft Foundry** — local and cloud execution through the Responses API.

🔹 **Deployment** — .NET 10 and Azure Developer CLI (`azd`), without manual Docker or ACR configuration.

🔹 **Human-in-the-loop** — decision recommendations rather than autonomous business actions.

📌 The implementation leverages the community package `ElBruno.AI.Decisions.Foundry`.

💡 **Key takeaway**

AI agents are not just about conversational interfaces and content generation. Specialized decision-making models can simplify architecture, reduce inference overhead, and make AI-powered business workflows more predictable.

🔗 Original article: [https://devblogs.microsoft.com/dotnet/build-a-decisionpowered-dotnet-agent-with-microsoft-agent-framework-and-microsoft-foundry/](https://devblogs.microsoft.com/dotnet/build-a-decisionpowered-dotnet-agent-with-microsoft-agent-framework-and-microsoft-foundry/)

#dotnet #CSharp #AI #AIAgents #MicrosoftAgentFramework #MicrosoftFoundry #Azure #SoftwareArchitecture
