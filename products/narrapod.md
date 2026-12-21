---
layout: product
title: NarraPod
permalink: /products/narrapod/
accent: "#0B0F17"
accent_ink: "#0B0F17"
accent_soft: "#0B0F17"
font: "Inter, ui-sans-serif, system-ui, sans-serif"
mark: /assets/img/narrapod/app-icon.png
mark_alt: "NarraPod pull-down screen logo"
---

*From outline to narrated show.*

## Why it exists

I turned one of my own slide decks into a narrated video: keynote-style slides, a script for each slide, a neural voice, captions and chapters. It worked well, but every step was manual. I wanted a studio that takes a creator from a rough outline to a finished, narrated show, and a place where several creators can publish those shows for listeners.

## What it is

NarraPod is a multi-creator platform for AI-narrated presentations and knowledge podcasts. A creator shapes an idea in a conversation, generates slides part by part, writes and refines the narration script, and publishes a synchronized 1080p video and an MP3 episode. Finished shows appear in a consumer portal with creator pages, synced chapters and podcast RSS feeds, and can be published straight to a YouTube channel.

The same studio can be driven from the built-in Studio AI chat or from an AI client such as Claude, Cursor, ChatGPT or Grok Bot through NarraPod's MCP (Model Context Protocol) server.

## Who it's for

Creators who want to turn knowledge, talks and explainers into narrated slide shows and podcast episodes, and listeners who want to watch or hear them. NarraPod is at private v1. Creator accounts are managed by an admin, and there is no public sign-up.

## Key features

- **Two ways to start an idea.** Stage 1 is a real conversation. Creators can use the built-in Studio AI chat, powered by Claude Haiku 4.5 on Amazon Bedrock, or bring their own AI client through MCP. Both write to the same episode outline.
- **Slides, part by part.** Stage 2 generates slides one part at a time with Claude Sonnet 4.6 on Amazon Bedrock, as bespoke SVG slides. Creators can add AI artwork from the OpenAI image API or upload their own slides.
- **Script first, then voice.** The narration script is written and edited before any audio is made. Creators can edit it freely or refine it with AI, then preview the Amazon Polly neural voice.
- **Per-part control.** Any slide or narration part can be regenerated, edited with a prompt, edited by hand, or replaced with the creator's own upload.
- **Server-side video and audio.** Stage 3 renders a synchronized 1080p MP4 with burned-in captions, plus an MP3, using ffmpeg and libass inside the serverless backend. Episodes are versioned, so a new render becomes v2 without losing v1.
- **Podcast RSS feeds.** Each creator gets a podcast feed that podcast apps can subscribe to.
- **Direct YouTube publishing.** A creator connects a YouTube channel once. NarraPod uploads the video with a resumable upload, writes a chaptered description and SEO tags with AI, and sets a 16:9 cover thumbnail, either a slide or an AI-generated cover.
- **A consumer portal.** Stage 4 gives listeners public creator showcase pages, clickable chapters that stay in sync with playback, category filtering, RSS feeds and a Light/Dark mode that is remembered.
- **MCP server with OAuth 2.1.** A remote MCP server at `/mcp` offers 14 tools that cover the full lifecycle, from outline to publishing. AI clients can connect with OAuth 2.1 sign-in or with scoped static tokens, side by side.
- **Connected apps under the creator's control.** The integrations page lists connected OAuth apps and lets the creator revoke one instantly.

## How it works

A creator signs in to the Studio and starts a new show. In Stage 1, the creator talks the idea through with the Studio AI chat, or asks a connected AI client to do it through MCP, until the outline and structure are settled.

In Stage 2, slides are generated part by part. The creator reviews each part, adjusts visuals, and locks the slides. Then the narration script is generated slide by slide. The creator edits or refines the script, previews the voice, and approves it before narration.

In Stage 3, the backend narrates each part with Amazon Polly and renders the MP4 and MP3, with captions. The creator can render a new version, generate the podcast RSS feed, or publish to YouTube with an AI-written chaptered description, tags and a cover thumbnail.

In Stage 4, the published show appears in the consumer portal on the creator's showcase page, with synced chapters, and in the creator's RSS feed.

## Architecture

### Overview

NarraPod is fully serverless on AWS, with zero always-on resources. Amazon CloudFront serves the Studio and consumer portal single-page app and the media from private S3 buckets through origin access control. One AWS Lambda function on Node.js 22 (arm64), packaged with ffmpeg and libass, serves the Studio API, the MCP server and the OAuth 2.1 endpoints, and renders the video and audio. Data lives in one on-demand DynamoDB table. Amazon Cognito handles creator sign-in, admin quotas and the OAuth login and consent screens. Amazon Bedrock, Amazon Polly and the OpenAI image API provide the AI writing, slides, voice and artwork. YouTube OAuth tokens are envelope-encrypted with AWS KMS. Infrastructure is defined with the AWS CDK.

### Stack by layer

<div class="table-wrap">
<table>
  <thead>
    <tr><th>Layer</th><th>What it uses</th></tr>
  </thead>
  <tbody>
    <tr>
      <td data-label="Layer">Clients</td>
      <td data-label="What it uses">The Creator Studio and the consumer portal in the browser, with persistent Light/Dark mode. AI clients: Claude, Cursor, ChatGPT and Grok Bot, through MCP. Podcast apps, through RSS.</td>
    </tr>
    <tr>
      <td data-label="Layer">Edge</td>
      <td data-label="What it uses">Amazon CloudFront. Private S3 buckets for the web app and media, reached only through origin access control.</td>
    </tr>
    <tr>
      <td data-label="Layer">Compute</td>
      <td data-label="What it uses">One AWS Lambda function, Node.js 22 on arm64, with ffmpeg and libass for 1080p MP4 and MP3 rendering and captions.</td>
    </tr>
    <tr>
      <td data-label="Layer">AI and voice</td>
      <td data-label="What it uses">Amazon Bedrock: Claude Haiku 4.5 for Stage 1 ideation chat, Claude Sonnet 4.6 for slides and narration scripts. Amazon Polly neural voices. OpenAI image API for AI artwork and cover thumbnails.</td>
    </tr>
    <tr>
      <td data-label="Layer">Data</td>
      <td data-label="What it uses">Amazon DynamoDB, one table, on-demand (PAY_PER_REQUEST). S3 for slides, uploads, rendered media and feeds.</td>
    </tr>
    <tr>
      <td data-label="Layer">Identity and MCP auth</td>
      <td data-label="What it uses">Amazon Cognito user pool for creator sign-in, admin quotas, and OAuth login and consent. MCP OAuth 2.1 with PKCE (S256), discovery, and Dynamic Client Registration, alongside scoped static bearer tokens.</td>
    </tr>
    <tr>
      <td data-label="Layer">Publishing</td>
      <td data-label="What it uses">Episode versions, per-creator podcast RSS feeds, and YouTube publishing through the YouTube Data API with resumable uploads.</td>
    </tr>
    <tr>
      <td data-label="Layer">Keys and deploy</td>
      <td data-label="What it uses">AWS KMS envelope encryption for YouTube OAuth tokens. Infrastructure as code with the AWS CDK.</td>
    </tr>
  </tbody>
</table>
</div>

### Design decisions

1. **Serverless, with nothing always on.** CloudFront, S3, Lambda and on-demand DynamoDB cost money only when someone uses them. Video rendering runs inside the same Lambda with ffmpeg, so there is no render server to keep running.

2. **Two doors into one outline.** Creators who like the built-in chat use it. Creators who prefer their own AI client connect it through MCP. Both write to the same episode outline, so the rest of the pipeline does not care which door was used.

3. **Script first, voice second.** Narration is generated only after the creator has reviewed and approved the script. Fixing wording in text is faster and cheaper than re-rendering audio.

4. **Part-by-part generation with per-part override.** Slides and scripts are produced one part at a time, and each part can be regenerated, prompt-edited, hand-edited or replaced with an upload. One weak slide never forces a rebuild of the whole show.

5. **OAuth 2.1 and scoped tokens side by side.** MCP clients that support OAuth sign in with PKCE, discovery and Dynamic Client Registration. Scripts and clients without OAuth keep using scoped static tokens. Creators can see and revoke connected OAuth apps at any time.

6. **Publishing tokens are encrypted.** YouTube OAuth tokens are envelope-encrypted with AWS KMS before they are stored, scoped to NarraPod.

7. **Async publishing.** Rendering and publishing run as background jobs that the Studio polls, so long renders are not cut off by the CDN's request timeout.

<figure class="diagram">
  <img src="{{ '/assets/img/narrapod/architecture.svg' | relative_url }}" alt="NarraPod layers: creators, AI clients and listeners; CloudFront and private S3; Lambda with ffmpeg and the MCP server with OAuth 2.1; Amazon Bedrock, Amazon Polly and the OpenAI image API; DynamoDB, Cognito and KMS; then episode versions, podcast RSS and YouTube.">
  <figcaption>Creators, AI clients and listeners reach CloudFront. One serverless function runs the Studio, the MCP server and media rendering, backed by managed AI, data, identity and key services.</figcaption>
</figure>

<figure class="diagram">
  <img src="{{ '/assets/img/narrapod/narrapod-architecture.png' | relative_url }}" alt="NarraPod architecture on AWS: creators, AI clients on MCP and listeners reach CloudFront and the S3 web app; one Lambda hosts the MCP server, the OAuth 2.1 server and the ffmpeg media renderer; Amazon Bedrock, Amazon Polly, the OpenAI image API, DynamoDB and the S3 media store; publishing outputs for episodes, RSS and YouTube; and security with Cognito, KMS and Connected OAuth Apps.">
  <figcaption>NarraPod on AWS, end to end: the deployment pipeline, the request, AI and auth flows, publishing outputs, and the security controls.</figcaption>
</figure>

<figure class="diagram">
  <img src="{{ '/assets/img/narrapod/flow.svg' | relative_url }}" alt="The four creator stages: ideation and structure, slides and script, assembly and publishing, and the consumer portal.">
  <figcaption>From outline to narrated show in four stages: ideate, build slides and script, assemble and publish, then listen in the consumer portal.</figcaption>
</figure>

## Screenshots

The Creator Studio, stage by stage, for the show "MCP Is the New API: Giving AI Agents Hands Without Giving Them the Keys".

<figure class="diagram">
  <img src="{{ '/assets/img/narrapod/stage-1-ideate.png' | relative_url }}" alt="NarraPod Studio Stage 1, Ideate with AI: the AI Show Producer chat on the left and the Live Show Outline on the right, with show title, visual theme, category, audience, target duration and the first outline parts.">
  <figcaption>Stage 1, Ideate with AI. The creator talks the idea through with the AI Show Producer, and the Live Show Outline takes shape beside the chat.</figcaption>
</figure>

<figure class="diagram">
  <img src="{{ '/assets/img/narrapod/stage-2a-slides.png' | relative_url }}" alt="NarraPod Studio Stage 2A, Draft and Lock Slides: a 1920 by 1080 slide editor showing slide 1 with bullet points and an AI technical illustration of how APIs and MCP relate, slide tabs above, and Manual Edit and Refine Slide with AI panels on the right.">
  <figcaption>Stage 2A, Draft &amp; Lock Slides. Each slide is reviewed in the 1920×1080 editor, edited by hand, regenerated, or refined with AI, then the slides are locked and the narration script is generated.</figcaption>
</figure>

<figure class="diagram">
  <img src="{{ '/assets/img/narrapod/stage-3-publish.png' | relative_url }}" alt="NarraPod Studio Stage 3, Narrate and Publish: Published Output v2 with Watch in Portal and downloads for MP4, MP3, SRT and VTT, Copy RSS URL and RSS Feed, version history, and a connected YouTube channel ready to publish.">
  <figcaption>Stage 3, Narrate &amp; Publish. Published Output v2 offers the MP4, MP3, SRT and VTT downloads and the podcast RSS feed, and the connected YouTube channel is ready for publishing.</figcaption>
</figure>

## Status and links

- Status: private v1 · personal build
- Released: December 21, 2026
- Access: private. Creator accounts are managed by an admin.

## Source code

Code lives in a private repository: [github.com/{{ site.github_user }}/narrapod](https://github.com/{{ site.github_user }}/narrapod) (private, not publicly viewable).

<p class="note">This link shows a 404 page to visitors. That's by design: the repository is private, and this portfolio repo holds no product code.</p>

## Brand

<div class="brand-lockup">
  <img src="{{ '/assets/img/narrapod/app-icon.png' | relative_url }}" width="72" height="72" alt="NarraPod pull-down screen logo">
</div>

<img src="{{ '/assets/img/narrapod/lockup.png' | relative_url }}" width="420" alt="NarraPod. From outline to narrated show.">

<ul class="swatches">
  <li><span class="chip" style="background:#0B0F17" aria-hidden="true"></span> #0B0F17 obsidian</li>
  <li><span class="chip" style="background:#131A26" aria-hidden="true"></span> #131A26 slate</li>
  <li><span class="chip" style="background:#F8FAFC" aria-hidden="true"></span> #F8FAFC white</li>
  <li><span class="chip" style="background:#94A3B8" aria-hidden="true"></span> #94A3B8 muted</li>
  <li><span class="chip" style="background:#38BDF8" aria-hidden="true"></span> #38BDF8 cyan</li>
  <li><span class="chip" style="background:#A855F7" aria-hidden="true"></span> #A855F7 violet</li>
  <li><span class="chip" style="background:#F59E0B" aria-hidden="true"></span> #F59E0B warm amber</li>
</ul>
