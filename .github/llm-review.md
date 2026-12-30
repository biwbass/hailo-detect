# Notes for the LLM reviewer

The reviewer ([biwbass/llm-reviewer](https://github.com/biwbass/llm-reviewer))
reads this file from the base branch.

## How this repo works

- A Python inference service for the Hailo-8 on the `ml` worker, with a
  small LAN-only web UI. This repo holds the app and its image; the
  manifests are in `biwbass/homelab-infra` (`apps/hailo-detect`), and CI
  opens the image-tag bump there.
- **HailoRT must match the host driver exactly.** `hailort` and
  `python3-hailort` are pinned to the host's version; bumping one without
  the other, or without the host, is a bug.
- **No privileged container and no `/dev/hailo0` mount.** The service talks
  to `hailort_service`, deliberately.

## The reviewer's own workflow

- `.github/workflows/llm-review.yml` calls a reusable workflow in
  `biwbass/llm-reviewer`, which isn't in this repo.
- It needs no `secrets:` block: the router key is in the
  runner's environment, and the review App's key comes from OpenBao at run
  time, for which the caller grants `id-token: write`.
- It already skips drafts and PRs from forks.
- `main` requires its "LLM review" check, which fails only on a change
  request; admins can override.

## What's worth a comment

- A HailoRT version change that doesn't match the host driver.
- A change that needs privileges or a device mount.
- An IP address or subnet: this repo is public.
