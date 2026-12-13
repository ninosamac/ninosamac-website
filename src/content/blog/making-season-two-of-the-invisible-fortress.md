---
title: Making season two of The Invisible Fortress, from the law down to the wire
date: 2026-12-10
description: >-
  Twelve more episodes, this time reading the RFCs and standards that sit under
  European payment rules. What I read, what moved under me while I worked, and
  what I found when I actually ran the test vectors.
hero: ./making-season-two-of-the-invisible-fortress.webp
heroAlt: "A glowing amber glass key standing upright beside a closed glass door with a keyhole, on a deep navy background"
heroCredit: "Illustration generated with an image model; the episode 19 background"
tags:
  - youtube
  - the-invisible-fortress
  - ai-assisted-development
  - side-projects
draft: false
---

Season one asked what the rules say. **Season two asks what travels on the
wire when a bank follows them.**

It is another twelve episodes, numbered 13 to 24, and it is a lot more
technical than the first season. Together they run a little over five hours. I
wrote it for people who build authentication and payments, and I wrote it as
reference material I wanted to have myself.

## The idea

The law names outcomes. Standards name mechanisms. The gap between them is
where banks decide.

So every episode follows one payment, a hundred and twenty-three euros and
fifty cents from one account to a merchant, and ends on the same three
questions. What does the law require? What does the standard deliver? What is
left for the bank to decide? The episodes go layer by layer: the connection and
its certificates, the OAuth flow and what hardens it, signatures on messages,
binding a code to the amount, passkeys, the old one-time codes, cards and 3-D
Secure, who writes all of this, where the new regulation stands, and what
quantum computing does to each layer.

## What I did differently

Season one tied every claim to a source I had read. Season two does the same,
but it also **runs things**. The WebAuthn specification publishes test vectors,
so I wrote the bank's side of the check and made it pass, then broke it on
purpose: one changed character in the origin, one flipped bit in the hash of the
site's identifier, an empty signature. Each one fails, and that is the whole of
the phishing resistance in three small experiments.

The same went for one-time codes. I ran every value in the appendices of the
HOTP and TOTP RFCs. Twelve of the eighteen time-based values did not match at
first, and the reason is a nice trap: the text gives one 20-byte test secret,
but the SHA-256 and SHA-512 rows only match when that string is repeated out to
the hash's block length. Anyone who follows the paragraph literally and tests a
SHA-256 token will decide their own code is wrong. It is not. The episode says
so, and says plainly that I did not check the errata.

## The ground moved while I worked

This is the part I did not expect. Reading standards is not like reading a
finished book, because they are being revised under you.

- **TLS 1.3 was replaced.** RFC 8446, which I had cited across several
  episodes, was obsoleted by RFC 9846 in July. The section numbers moved, one
  quotation changed, and I went back through the scripts and the claim tables to
  fix every citation.
- **CTAP went from 2.2 to 2.3.** Same job, same checks of the sections I quote.
- **The payment regulation moved.** The new Payment Services Regulation and the
  third directive were one step from the finish line when I wrote the episode,
  and the official procedure pages said a plenary vote was scheduled for
  mid-December. I wrote that as a forecast, not a fact.

Each time, the rule was the same as in season one: if I cannot read the new
text, the claim waits or it comes out.

## A finding I did not plan

In the last episode I asked one more question of every layer: what happens when
the cryptography under it stops being safe? So I searched the protocol texts
for the word "quantum". WebAuthn, CTAP, DPoP, the mutual-TLS binding, HTTP
message signatures, the FAPI profiles, TLS 1.3 and 3-D Secure: zero hits. The
law too. That does not mean the texts are broken. It means they treat the
algorithms as parameters, and the work is in what those parameters get set to.
The episode goes through which standards exist for that and which gaps are
still open.

## The craft side

- **Diagrams that follow the narration.** The protocol diagrams are drawn by
  code, and each step appears when the narration reaches it. Getting that right
  meant taking the timing from the aligned captions and moving every diagram
  onto the paragraph that first describes it. I found a lot of diagrams that
  sat one paragraph too late, and the steps played over unrelated narration.
- **Real photos and film.** For the first time there are public-domain photos
  and film clips, from national archives and Wikimedia Commons, such as a 1939
  US Treasury film about counterfeit money, a seal from 1505, and early
  telephone switchboards. Each one is credited in the description.
- **An image model with a bad day.** One opening picture came out as banded
  noise twice in a row with the same fixed seed. The cure was not a new seed but
  rewording the prompt.

## Watch

[Season two on YouTube](https://www.youtube.com/playlist?list=PLWCwPyLz_rXY).
If you work on payments or logins, episodes 15 to 19 on OAuth, signatures, binding
the code and passkeys are the closest to daily work, and episode 24 is the one
about the quantum horizon.

As before, the narration is a synthetic voice, the illustrations are
AI-generated unless credited, and the videos are labelled that way on YouTube.
Educational overview, not legal or financial advice. Tell me what I got wrong.
