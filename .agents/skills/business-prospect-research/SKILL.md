---
name: business-prospect-research
description: "Find and qualify potential small-business customers."
version: 1.0.0
author: "aurangzaibkhanlri-bit; Hermes Agent"
license: MIT
metadata:
  hermes:
    tags: [business, prospects, lead-research, sales]
    category: research
---

# Business Prospect Research

Research potential business customers using public, relevant information. Produce a small, well-qualified prospect list rather than a huge unverified database. This skill finds and evaluates prospects; it does not contact them.

## When to Use

Use when asked to find businesses that may need website improvements, landing pages, social content, or simple customer-support automation.

## Prerequisites

Use configured `web_search` and `web_extract` where available. If web tools are unavailable, explain the limitation and do not invent businesses or contact details.

## How to Run

Ask for a target niche and geography only if they are not already specified. Start with 10–20 prospects maximum per research batch.

## Quick Reference

| Output | Requirement |
|---|---|
| Business | Name and official website |
| Location | City and country |
| Evidence | Public page showing the business is active |
| Opportunity | Specific, observable improvement |
| Contact route | Public business contact page or generic business email only |
| Fit score | 1–5, with a short reason |
| Confidence | High, medium, or low |

## Procedure

1. Search for businesses in the requested niche and geography.
2. Prefer official websites, business directories, and public business profiles.
3. Confirm each prospect exists and appears active using at least one source; use a second source for high-priority prospects.
4. Inspect the business's public website or public profile. Record only specific, observable opportunities, such as missing mobile call-to-action, unclear service descriptions, broken navigation, outdated public information, or inconsistent social posting.
5. Include the exact source URLs and the date researched. Separate observed facts from hypotheses.
6. Score fit: 5 means a clear, relevant problem and a plausible service match; 1 means weak evidence or poor fit.
7. Return a concise table and recommend the five strongest prospects for human review.

## Pitfalls

- Never invent a business, URL, email address, owner name, problem, or result.
- Do not collect sensitive personal data or private contact details.
- Do not bypass logins, CAPTCHAs, paywalls, robots restrictions, or website terms.
- Do not mass-scrape or create large lists of low-quality contacts.
- Do not treat a missing website feature as proof that the business wants to buy.
- Do not send messages, submit forms, or make commitments.

## Verification

Every listed prospect must have a working source URL, a clear business identity, and a concrete reason for inclusion. Mark uncertain details as unverified rather than guessing.
