# QHands Verify (GitHub Action)

Re-checks QHands claims against Concordium **testnet** on a schedule, with no keys and no account. It runs the [`qhands-verify`](https://www.npmjs.com/package/qhands-verify) CLI from npm. Testnet only; EUDemo is a test token.

- `day`: verifies the SLH-DSA signature of the daily Merkle root, recomputes the root from the sealed events, checks every ML-DSA-65 seal, follows the link to the previous day, and compares the Concordium RegisterData anchor. Ed25519 is not trusted at any step.
- `task`: verifies a task's Ed25519 + ML-DSA-65 receipt, its Q-Seals, and reads the `HND1` anchor back from the node.

The job fails when any check fails.

```yaml
on:
  schedule: [{ cron: '15 1 * * *' }]
  workflow_dispatch:
jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: goat-dev8/qhands-verify-action@v1
        with:
          history-key-sha256: <pinned sha256 from /history/<date> historyKeySha256>
          task: T-35c9f4f4d8   # optional
```

Only a task:

```yaml
      - uses: goat-dev8/qhands-verify-action@v1
        with: { date: skip, task: T-35c9f4f4d8 }
```

| Input | Default | Meaning |
|---|---|---|
| `api-url` | `https://qhands-api.onrender.com` | QHands API to read the claims from (it is not trusted) |
| `date` | yesterday (UTC) | Day to verify, or `skip` |
| `history-key-sha256` | empty | Pin the history key to remove trust in the API's key claim |
| `task` | empty | Task id to verify as well |
| `cli-version` | `0.1.0` | `qhands-verify` version |
| `grpc` | `grpc.testnet.concordium.com:20000` | Concordium testnet node |

A day that was never closed answers `no_day_root`, and the job fails.

Source of the CLI and of QHands: [goat-dev8/qhands](https://github.com/goat-dev8/qhands). License: MIT.
