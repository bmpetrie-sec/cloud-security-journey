# Lab 01 — IAM Least Privilege & S3 Public Access Guardrail

**Date:** 2026-12-14  
**Region:** eu-north-1 (Stockholm)

## What I did
- Created programmatic IAM user `lab-analyst` with `AmazonS3ReadOnlyAccess`.
- Downloaded CLI access key CSV (stored offline, never committed).
- Created S3 bucket `[brianpetrie-cloud-lab-2026]` with Block Public Access enabled.
- Simulated a misconfiguration by editing Block Public Access, recorded the warning, and reverted it back to On.

## Key findings
- IAM users are now restricted to programmatic access; human console access uses Team/Builder ID.
- `AmazonS3ReadOnlyAccess` allows read/list but denies write/delete.
- Block Public Access warning: "Updating the Block Public Access settings for this bucket will affect this bucket and all
- objects within. This may result in some objects becoming public.]"
- Why it matters: disabling this guardrail is the exact misconfiguration behind major public cloud data breaches.

## Evidence
- `aws-free-plan-proof.png`
- `s3-public-warning.png`
