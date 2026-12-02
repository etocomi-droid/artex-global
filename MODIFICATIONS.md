# Modifications

This repository is a modified version of [jiwoochris/artex-global](https://github.com/jiwoochris/artex-global),
licensed under the GNU Affero General Public License v3.0 (see `LICENSE`).
It is based on upstream commit `06b36d7` (2026-11-19).

## Changes

| Date | By | File | Change |
|---|---|---|---|
| 2026-12-02 | Unlimited AM Inc. (VibeGuard) | `agent/provider.go` | Added `injectAnthropicPromptCache`, called from `quotaAwareTransport.RoundTrip`. It adds Anthropic prompt-caching breakpoints (tools, system prompt, latest turn) to outgoing `/v1/messages` requests so repeated input is billed at the cache rate. It only touches Anthropic messages requests and leaves the request unchanged on any parse error. No other files were changed. |

## Usage

VibeGuard runs this version in an isolated sandbox, only against sites whose owners have verified ownership and approved the test.
