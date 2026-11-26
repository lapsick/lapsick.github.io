---
title: Exploring AG-UI with Angular, Microsoft Agent Framework, and ABP
slug: ag-ui-angular-agent-framework-abp
summary: A small catalog assistant demo connects Angular, Microsoft Agent Framework, and an ABP backend, with streamed responses, an AG-UI event inspector, and a mock mode.
publishDate: 2026-11-26
tags: [ai, agents, ag-ui, angular, dotnet, abp, microsoft-agent-framework]
draft: false
---

I’ve been exploring AG-UI with a small demo that connects Angular, Microsoft Agent Framework, and an ABP backend.

The idea is simple: a catalog assistant can call a backend service to find products, while the UI displays streamed text, product results, and the AG-UI events behind the conversation.

Having an event inspector made the flow much easier to understand—from tool calls to response chunks.

One practical lesson: a generic streaming error can hide a very specific problem. In my case, `RUN_ERROR` turned out to be exhausted OpenAI API credits. Adding server logging exposed the actual cause.

The demo also includes a mock mode, so you can explore the protocol without an API key.

A useful experiment in connecting an AI conversation to application behavior.

Code: [github.com/lapsick/abp-agui-demo](https://github.com/lapsick/abp-agui-demo)
