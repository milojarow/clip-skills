# CLAUDE.md

This file provides guidance to Claude Code when working with this repository.

## Project Overview

This is the **clip-skills** repository — a Claude Code skill for using the **Clip** (payclip.com) payments REST API in Mexico.

**Repository**: https://github.com/milojarow/clip-skills

**Purpose**: an operating manual for driving Clip's REST API — authentication (the `Authorization: Basic` vs `x-api-key` split), the back-office APIs (Transactions, Deposits, Refunds), online payments (Checkout payment links, Transparent Checkout: card tokens + payments), the PinPad present-card API, the three webhook flavors, and the sandbox — plus the **device-integration decision** (which Clip readers are driven by the REST API vs the on-device Android SDK).

## Repository Structure

```
clip-skills/
├── .claude-plugin/          # Claude Code plugin configuration (marketplace.json, plugin.json)
├── CLAUDE.md                # This file
├── README.md                # Project overview
├── LICENSE                  # MIT License
├── evaluations/             # GREEN test scenarios for the skill
│   └── clip/
└── skills/
    └── clip/                # The Clip payments API operating manual
        ├── SKILL.md         # Entry point: surface map, auth model, device routing
        └── reference/       # Depth (progressive disclosure), one file per API area
```

## The skill

### clip
Clip payments REST API operating manual. Covers authentication (Base64 token; `Authorization: Basic` for Transactions/Refunds/Transparent-Checkout/PinPad vs `x-api-key` for Deposits/Checkout-v1), the back-office reporting APIs (Transactions, Deposits/Settlements, Refunds), online payments (Checkout payment links + Transparent Checkout: `card_tokens` → `payments`), the PinPad present-card API (`api.payclip.io/f2f/pinpad/v1`) and its reader-compatibility caveat, the five webhook payloads (three thin pings: Transparent Checkout / Checkout-v2 / PinPad; two data-carrying: Checkout-v1 / Postback-POS), reconciliation keys, and the sandbox (Transparent-Checkout only).

## Skill Activation

Activates when a query matches its description triggers — using the Clip / payclip payments API in Mexico, charging cards with a Clip terminal, pulling transaction or deposit reports, issuing refunds, generating payment links, tokenizing cards, or handling Clip webhooks.

## Updating this skill

After any session that discovers a new endpoint, hits a new API wall, or clarifies a device-integration path. Keep entries **generic** — patterns and examples, never real API keys, terminal serial numbers, merchant IDs, or business names. The git log of this repo is the diary.
