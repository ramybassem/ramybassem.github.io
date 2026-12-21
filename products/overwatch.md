---
layout: product
title: Overwatch
permalink: /products/overwatch/
accent: "#0d1a3b"
accent_ink: "#0d1a3b"
accent_soft: "#f4f6fb"
font: "Inter, ui-sans-serif, system-ui, sans-serif"
mark: /assets/img/overwatch/app-icon.png
mark_alt: "Overwatch radar emblem"
---

*Situational awareness, heard and understood.*

## Why it exists

When something happens nearby, the first word is usually on the radio, long before it shows up in an app or the news. Listening to a scanner all day isn't realistic, and most of the traffic is routine. I wanted a system that listens for me, turns radio calls into plain incidents, and tells me what actually matters to my family, without sending any of it to someone else's cloud.

## What it is

Overwatch is my private, offline-first scanner intelligence system. A software-defined radio and SDRTrunk decode the local public-safety trunked radio systems. Every call is recorded, transcribed on a local GPU, grouped with the calls around it, and turned into an incident with a type, a place, the units involved, and a severity. Incidents land on an offline map and get ranked by how serious they are and how close they are to the places I care about.

Everything that listens, transcribes and thinks runs on one machine at home. A separate, view-only cloud portal lets me check in from my phone when I'm away.

## Who it's for

Me and my family. Overwatch is a personal build for preparedness and situational awareness. It is not a public service, and there is no public sign-up.

## Key features

- **Every call, transcribed locally.** faster-whisper on a local CUDA GPU turns each recorded call into text within seconds. Audio and transcripts never leave the house. Encrypted talkgroups are skipped.
- **Calls grouped into conversations.** Related transmissions, a dispatch, the units answering, the updates from the scene, are joined into one conversation instead of a wall of fragments.
- **Incidents, not noise.** A local model (Ollama) plus a 10-code and signal-code dictionary pulls out the incident type, the location as heard, the units and the severity. Incidents are living records that update as more calls come in.
- **Red, yellow and blue tiers.** Each incident is tiered: red means avoid the area, yellow means caution, blue means routine. Routine traffic stays out of the way unless I ask for it.
- **Offline geocoding and an offline map.** Locations are matched against a local street and intersection index and placed on a self-hosted map. No geocoding or map-tile service is called at run time.
- **Ranked by what matters.** A priority engine scores incidents by severity and distance from my own zones. Zones live only in a private local config file, never in code or the cloud.
- **Card and map work together.** Hovering an incident card highlights its point on the map, and hovering the point highlights the card.
- **Weather in the same view.** NWS alerts appear alongside radio incidents.
- **A view-only portal for when I'm away.** A filtered copy of incidents syncs to a small AWS portal behind invite-only sign-in. It can be read. It can't control anything at home.

## How it works

An Airspy R2 receiver feeds SDRTrunk, which follows the P25 trunked control channels and writes one recording per call, tagged with the talkgroup and time. A watcher picks up each new recording and transcribes it with faster-whisper on the GPU, writing the result to SQLite.

The pipeline then groups the call into a conversation, extracts the incident details with a local model and the code dictionary, geocodes the location against the offline street index, and scores and tiers the incident. The local portal on the home network shows incidents, conversations, raw calls and weather, with a map.

A cloud_sync service signs and pushes a filtered, view-only copy of the incidents to AWS. The cloud portal is served from S3 through CloudFront, with sign-in through Amazon Cognito.

## Architecture

### Overview

Overwatch is local-first. A single home server runs the radio decoder, speech-to-text, the language model, the geocoder, the database and the portal. Nothing in the listening and understanding path depends on the internet. The only cloud piece is a view-only mirror: cloud_sync pushes signed, filtered incident data to an ingest Lambda, which stores it in DynamoDB. The phone-friendly portal reads it through API Gateway and Lambda, served by CloudFront from S3, behind Amazon Cognito.

### Stack by layer

<div class="table-wrap">
<table>
  <thead>
    <tr><th>Layer</th><th>What it uses</th></tr>
  </thead>
  <tbody>
    <tr>
      <td data-label="Layer">Radio</td>
      <td data-label="What it uses">Airspy R2 software-defined radio. SDRTrunk decodes P25 trunked systems and records each call.</td>
    </tr>
    <tr>
      <td data-label="Layer">Speech to text</td>
      <td data-label="What it uses">faster-whisper on a local NVIDIA GPU (CUDA), watching the recordings folder.</td>
    </tr>
    <tr>
      <td data-label="Layer">Intelligence</td>
      <td data-label="What it uses">Python pipeline: conversation grouping, extraction with a local model through Ollama plus a 10-code and signal-code dictionary, an offline geocoder, and a priority and tier engine.</td>
    </tr>
    <tr>
      <td data-label="Layer">Data</td>
      <td data-label="What it uses">SQLite for calls, conversations and incidents. A local street and intersection index. Self-hosted map tiles.</td>
    </tr>
    <tr>
      <td data-label="Layer">Local portal</td>
      <td data-label="What it uses">Python web server with a vanilla JavaScript front end and MapLibre GL, on the home network only.</td>
    </tr>
    <tr>
      <td data-label="Layer">Cloud mirror</td>
      <td data-label="What it uses">cloud_sync (signed pushes). AWS: S3, CloudFront, API Gateway, Lambda, DynamoDB and Cognito, deployed with the AWS CDK.</td>
    </tr>
  </tbody>
</table>
</div>

### Design decisions

1. **Local first, offline by default.** Decoding, transcription, extraction and geocoding all run on hardware I own. If the internet drops, Overwatch keeps listening and catches up the cloud mirror when it's back.

2. **Privacy by design.** The places I care about live only in a private local config file. They never go into source control, the cloud, or logs. The cloud mirror is filtered and view-only.

3. **Incidents are living records.** A first dispatch is low-confidence. Each new call can add units, refine the location or raise the severity, and confidence rises as the story confirms.

4. **Rules first, model second.** A code dictionary and signal codes handle the common, structured traffic quickly and predictably. The local model fills in the free-form parts.

5. **Quiet unless it matters.** Tiers and zone-aware scoring keep routine traffic out of the way, so the screen stays readable on a busy night.

<figure class="diagram">
  <img src="{{ '/assets/img/overwatch/architecture.svg' | relative_url }}" alt="Overwatch layers: Airspy R2 and SDRTrunk, the recordings watcher and faster-whisper, grouping, extraction, geocoder and priority, SQLite and the local portal, then cloud_sync, the AWS portal and Cognito.">
  <figcaption>Radio to recordings to transcripts to incidents, all on one home server. A filtered, view-only copy syncs to AWS.</figcaption>
</figure>

<figure class="diagram">
  <img src="{{ '/assets/img/overwatch/overwatch-architecture.png' | relative_url }}" alt="Overwatch architecture: on the home server, Airspy R2 and SDRTrunk feed faster-whisper, the incident pipeline, SQLite and the local web portal; user-defined zones stay in local untracked config; overwatch-cloudsync pushes a signed, filtered copy to an ingest Lambda, DynamoDB mirror, CloudFront portal and Cognito in AWS.">
  <figcaption>Overwatch, end to end: the local-to-cloud pipeline, the home server, the view-only AWS mirror, and the privacy and security controls.</figcaption>
</figure>

<figure class="diagram">
  <img src="{{ '/assets/img/overwatch/flow.svg' | relative_url }}" alt="The life of one call: heard and recorded, transcribed and grouped, turned into an incident with a map point and a tier, then shown in the local and cloud portals.">
  <figcaption>The life of one radio call, from the air to a ranked incident on the map.</figcaption>
</figure>

## Screenshots

All screenshots use invented sample data. The map base is a plain, neutral background with no streets or place names, so no real location is shown.

<figure class="diagram">
  <img src="{{ '/assets/img/overwatch/overwatch-map.png' | relative_url }}" alt="Overwatch map view: sample incident markers colored red, yellow and blue by tier, a dashed sample DEMO ZONE circle, and the incident card panel on the right, on a plain neutral background.">
  <figcaption>Map view. Incident markers are colored by tier (red: avoid area, yellow: caution, blue: routine), with the incident cards beside the map. Sample data and a sample zone.</figcaption>
</figure>

<figure class="diagram">
  <img src="{{ '/assets/img/overwatch/overwatch-weather.png' | relative_url }}" alt="Overwatch weather view: sample current conditions, sample severe thunderstorm warning and flood watch cards, a blurred weather map, and a sample forecast strip.">
  <figcaption>Weather view. Conditions heard on NOAA Weather Radio, watches and warnings, and the forecast. Sample data; the weather map is blurred.</figcaption>
</figure>

<figure class="diagram">
  <img src="{{ '/assets/img/overwatch/overwatch-conversations.png' | relative_url }}" alt="Overwatch conversations view on desktop, with sample conversations grouped from related calls and placeholder street names.">
  <figcaption>Conversations. Related calls are grouped into one conversation with a short title. Sample data.</figcaption>
</figure>

<figure class="diagram">
  <img src="{{ '/assets/img/overwatch/overwatch-incidents.png' | relative_url }}" alt="Overwatch incident list with sample incidents, tier badges, status, a sample zone badge and the address as heard.">
  <figcaption>Incident list, newest first, with tier, status and the address as heard. Sample data.</figcaption>
</figure>

## Status and links

- Status: stable-v1 · personal build
- Released: December 12, 2026
- Access: private. There is no public portal.

## Source code

Code lives in a private repository: [github.com/{{ site.github_user }}/overwatch](https://github.com/{{ site.github_user }}/overwatch) (private, not publicly viewable).

<p class="note">This link shows a 404 page to visitors. That's by design: the repository is private, and this portfolio repo holds no product code.</p>

## Brand

<div class="brand-lockup">
  <img src="{{ '/assets/img/overwatch/app-icon.png' | relative_url }}" width="72" height="72" alt="Overwatch radar emblem">
</div>

<ul class="swatches">
  <li><span class="chip" style="background:#070f26" aria-hidden="true"></span> #070f26 navy</li>
  <li><span class="chip" style="background:#12224d" aria-hidden="true"></span> #12224d navy 700</li>
  <li><span class="chip" style="background:#f0a830" aria-hidden="true"></span> #f0a830 amber</li>
  <li><span class="chip" style="background:#ffc45a" aria-hidden="true"></span> #ffc45a amber light</li>
  <li><span class="chip" style="background:#e8eefc" aria-hidden="true"></span> #e8eefc text</li>
  <li><span class="chip" style="background:#5aaaff" aria-hidden="true"></span> #5aaaff routine blue</li>
</ul>
