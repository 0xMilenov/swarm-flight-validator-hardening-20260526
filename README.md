# Swarm Validator-Hardened Submission

Prepared: 2026-05-26

This repository contains a Swarm submission package prepared for a fresh validator run.

## Package

- File: `submission.zip`
- SHA256: `e2f46e94a3692ca9615cedc156b4306bc6cfec0d22ec2013318157254a55b633`
- Size: `28,259,709` bytes
- Verification: `swarm model verify` passed on the preparation VM.

## Contents

The package contains only:

- `drone_agent.py`
- `goal_detector.onnx`
- `goal_detector_legacy.onnx`
- `requirements.txt`

## Source

This package is the validator-hardening candidate prepared from the Swarm miner development branch. It adds runtime action sanitization and exception-safe fallback behavior while preserving the submitted controller behavior.
