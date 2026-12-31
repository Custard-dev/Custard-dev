Writing Go CLIs, small backend services, and occasional OSS PRs.

Go で CLI ツールやバックエンドサービスを作って、OSS にも PR を送っています。

## Projects

- [runecount](https://github.com/Custard-dev/runecount) - count lines, words, UTF-8 runes and bytes from files or stdin
- [epoch](https://github.com/Custard-dev/epoch) - convert Unix timestamps and datetimes
- [cidr](https://github.com/Custard-dev/cidr) - inspect, split, merge and check IPv4/IPv6 CIDRs
- [probe](https://github.com/Custard-dev/probe) - check HTTP/HTTPS endpoints concurrently
- [kv](https://github.com/Custard-dev/kv) - in-memory key-value HTTP API server with TTL, persistence and metrics
- [sift](https://github.com/Custard-dev/sift) - parallel text search CLI
- [hookd](https://github.com/Custard-dev/hookd) - webhook delivery and retry service (PostgreSQL, metrics, k8s, Terraform)

## Contributions

- [wonderg/kubemask#126](https://github.com/wonderg/kubemask/pull/126) - Check prompt output directory before creating a session file
- [rohitgollarahalli/mcpx#329](https://github.com/rohitgollarahalli/mcpx/pull/329) - Support `pipeDelimited` and `spaceDelimited` query arrays
- [wonderg/kubemask#128](https://github.com/wonderg/kubemask/pull/128) - Drop empty ReplicaSets and show counts and a `--workloads` hint on live limit errors
- [rohitgollarahalli/mcpx#337](https://github.com/rohitgollarahalli/mcpx/pull/337) - Detect and decode hidden text in Unicode variation selectors and filler characters
- [wonderg/kubemask#132](https://github.com/wonderg/kubemask/pull/132) - Add `--namespace` flag for manifests without `metadata.namespace`
- [version-fox/vfox#1135](https://github.com/version-fox/vfox/pull/1135) - Name destination instead of probe file in `migrate` validate errors
- [rohitgollarahalli/mcpx#365](https://github.com/rohitgollarahalli/mcpx/pull/365) - Add `--demo` flag for built-in sample report
- [version-fox/vfox#1137](https://github.com/version-fox/vfox/pull/1137) - Check plugin directory before printing `remove` banner
- [rohitgollarahalli/mcpx#375](https://github.com/rohitgollarahalli/mcpx/pull/375) - Report tool count and size deltas when scanning with `--baseline`
- [rohitgollarahalli/mcpx#389](https://github.com/rohitgollarahalli/mcpx/pull/389) - Warn when `cors.allowed_origins` is set while `cors.enabled` is not `true`
- [devantler-tech/ksail#9481](https://github.com/devantler-tech/ksail/pull/9481) - Verify KWOK kubeconfig context exists after cluster create
- [rohitgollarahalli/mcpx#403](https://github.com/rohitgollarahalli/mcpx/pull/403) - Add `--format markdown` and `--markdown-out` to `mcpx scan`
- [rohitgollarahalli/mcpx#408](https://github.com/rohitgollarahalli/mcpx/pull/408) - Write Markdown scan report to the GitHub Action job summary

## Articles

- [Goでキャンセル済みのcontextを渡してもselectをすり抜けた話](https://zenn.dev/custard_dev/articles/31705efe90cd02) (Zenn)
- [OSSのPRで「Luaが2回ロードされる」とレビューされて直した話](https://zenn.dev/custard_dev/articles/1f5974fb602ef8) (Zenn)
- [PostgreSQLのFOR UPDATE SKIP LOCKEDでGoのWebhook配送ワーカーを書いたメモ](https://zenn.dev/custard_dev/articles/a3ff1e2f31a5c9) (Zenn)
- [GoのWebhook配送ワーカーにSSRF対策を入れたメモ](https://zenn.dev/custard_dev/articles/734d29037d598b) (Zenn)
- [kindで2 Pod同時に立てたらCREATE TABLE IF NOT EXISTSが23505で落ちた話](https://zenn.dev/custard_dev/articles/0c767680be4091) (Zenn)

## Contact

Open to contract or part-time Go work (backend / CLI).

Go のバックエンドや CLI の開発・改善、DM から相談できます（業務委託・副業）。

- X: [@custard_dev](https://x.com/custard_dev) (DMs open / DM 可)
- Zenn: [custard_dev](https://zenn.dev/custard_dev)
