# Stage321: Signed Proof URL (REMEDA)

Convert untrusted AI vulnerability results into **externally verifiable signed proof**.

Stop trusting AI. Start verifying.

## Overview

Stage321 extends Stage320 by adding a detached GPG signature to the proof JSON.

This means the proof is not only public and tamper-detectable, but also signed by an identifiable issuer.

## Live Demo

https://mokkunsuzuki-code.github.io/stage321/

Example Proof:

https://mokkunsuzuki-code.github.io/stage321/proof/demo-ai-vulnerability.html

## What This Proves

Stage320 proved:

AI → Verification → Proof URL

Stage321 adds:

Proof JSON → GPG Signature → Third-party verification

## Signed Proof Files

- `demo-ai-vulnerability.json`
- `demo-ai-vulnerability.json.sig`

## Verify Signature

```bash
gpg --verify demo-ai-vulnerability.json.sig demo-ai-vulnerability.json

Expected result:

Good signature from "Motohiro Suzuki <mokkun.suzuki@gmail.com>"
Why This Matters

SHA256 proves the data has not changed.

GPG signature proves who approved the proof.

Together, they create a stronger evidence layer for AI vulnerability verification.

Next
Stage322: Proof history / chain
Stage323: API-based proof issuance
Stage324: SaaS usage control and upgrade flow
License

MIT License
