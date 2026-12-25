# Grayten SMS Forwarder

**A modem that forwards its own messages.**

[English](README.md) · [فارسی](README.fa.md)

![Status](https://img.shields.io/badge/status-in%20build-0969da?style=flat-square) ![Core](https://img.shields.io/badge/core-private-57606a?style=flat-square) ![Evidence](https://img.shields.io/badge/evidence-dated%202026--12--25-1a7f37?style=flat-square)



> This is a public showcase. The product core is private; no operational
> code, keys or user data are published here. Status figures below are
> read from the private repository and dated 2026-12-25, so the work can be
> judged on evidence rather than claims.

## The problem

Important SMS land on a SIM inside a modem nobody watches. Checking them means logging into a panel by hand, and the modem’s small memory fills silently.

## Who it serves

Anyone running an always-on OpenWrt router with a cellular modem who needs those messages on real phones, without a laptop in the loop.

## Design

- Runs on the router itself; no laptop, no chat bot dependency.
- Reads the modem’s real memory counter before every cycle and prunes by policy, never blindly.
- Unknown and pre-activation messages are protected in the first version.
- Failure is recorded as failure; nothing is marked sent on hope.

## Architecture, at showcase level

OpenWrt-side automation talking to the modem panel, with a small dashboard. This showcase publishes no numbers, credentials or message content.

## Honest status — 2026-12-25

| Evidence | Figure |
| --- | --- |
| Persian SMS read from modem | **Verified** |
| Repository created | **2026-11-27** |
| Automatic sending | **Not yet verified** |
| Open issues | **0** |

Automatic sending got a failure response in testing and is not claimed as working; the successful request shape still has to be proven on the modem.

## Why a private core with a public showcase

The users' data is a trust and the core is the asset. This page shows the
problem, the design and the dated evidence — enough for an employer or
partner to judge the work, nothing an imitator can lift.
