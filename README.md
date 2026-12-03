# StreamPay — Continuous Payroll, Cliff Vesting & Atomic Split Streaming on Gno.land

**StreamPay** is a native Gno.land (`onyx-1`) streaming payment protocol for DAO contributor payroll, cliff-vested grants, and atomic multi-recipient treasury splits—combining a reusable pure math & SVG package (`p/`) with a stateful escrow realm (`r/`) and a live `onyx-1` RPC web dashboard.

- **Live On-Chain gnoweb Realm (`onyx-1`):** https://onyx.testnets.gno.land/r/g1n7vcwx7wgyydxtwwzwey78naquv4gj7cswqdh9/streampay
- **Live On-Chain Pure Package (`onyx-1`):** https://onyx.testnets.gno.land/p/g1n7vcwx7wgyydxtwwzwey78naquv4gj7cswqdh9/streampay
- **Live On-Chain JSON API (`vm/qrender`):** https://onyx.testnets.gno.land/r/g1n7vcwx7wgyydxtwwzwey78naquv4gj7cswqdh9/streampay:api/state
- **Live Real-Time Web Dashboard:** https://teylerboal-dev.github.io/streampay/

---

## Architecture

```mermaid
flowchart LR
    User["Sender / DAO / Recipient"] -->|"gnokey maketx call (-send ugnot)"| Realm["r/.../streampay\nStateful Escrow Realm"]
    Realm -->|"import pure math + split + SVG"| Pure["p/.../streampay\nPure Reusable Package"]
    Realm -->|"Ephemeral BankerTypeRealmSend"| Bank["Gno Bank Module (ugnot)"]
    Realm -->|"Render('') / :stream/{id} / :addr/{a}"| Gnoweb["gnoweb Native UI + Inline SVG"]
    Realm -->|"vm/qrender :api/state"| Web["Live Web Dashboard\n(Per-Second Streaming Ticker)"]
```

### 1. Pure Reusable Package (`p/streampay`)
Any Gno realm can import `gno.land/p/g1n7vcwx7wgyydxtwwzwey78naquv4gj7cswqdh9/streampay`:
- **`MulDivFloor(a, b, d)`**: Overflow-safe `int64` fixed-point division without intermediate `int64` overflow.
- **`VestedAmount(total, start, cliff, end, now)`**: Monotonic linear vesting with cliff gating, bounded strictly to `[0, total]`.
- **`SplitAmounts(total, weightsBps)`**: Exact 10,000-bps multi-recipient split with deterministic remainder distribution so `sum(parts) == total` (zero dust loss).
- **`TopUpNewEndTime(...)`**: Rate-preserving stream extension on top-ups.
- **`RenderBannerSVG` & `RenderStreamTimelineSVG`**: Pure on-chain Base64 SVG telemetry banners and stream timeline charts (with cliff markers) rendered directly in `gnoweb`.

### 2. Stateful Escrow Realm (`r/streampay`)
- `CreateStream(cur, recipient, title, startOffsetSec, cliffSec, durationSec, cancelable)`
- `CreateSplitStreams(cur, title, recipientsBps, startOffsetSec, cliffSec, durationSec, cancelable)`
- `Withdraw(cur, streamID, amount)` (`amount == 0` claims full vested balance)
- `BatchWithdraw(cur, streamIDs)`
- `TopUpStream(cur, streamID)` (extends `EndTime` proportionally while keeping per-second flow rate smooth)
- `CancelStream(cur, streamID)` (pays accrued vested balance to recipient and refunds unvested balance to sender in one atomic transaction)
- `TransferRecipient(cur, streamID, newRecipient)`

---

## Security & Accounting Invariants (Gno v1.8.1)

| Invariant | Enforcement |
| :--- | :--- |
| **No cross-realm phantom payment drain** | All payable entrypoints (`CreateStream`, `CreateSplitStreams`, `TopUpStream`) enforce `cur.Previous().IsUserCall()` before reading `unsafe.OriginSend()`. |
| **Ephemeral banker capability** | `banker.NewBanker(banker.BankerTypeRealmSend, cur)` is instantiated on demand and never persisted in realm state. |
| **Checks-Effects-Interactions** | All stream balances, statuses, and global totals update before any `SendCoins` transfer. |
| **Exact 1:1 Balance Conservation** | `TotalLocked() == sum(activeStream.RemainingLocked()) == realmBankBalance` verified in unit tests down to 0 `ugnot` dust. |
| **gnoweb Markdown Safety** | All user titles are stripped via `p/nt/markdown/sanitize/v0` and escaped with `sanitize.TableCell` / `sanitize.InlineText`. |

---

## Verified `onyx-1` Testnet Deployments & Live Transactions

| Step | Action | Block Height | Transaction Hash (`onyx-1`) |
| :--- | :--- | :---: | :--- |
| 1 | Deploy Pure Package `p/.../streampay` | `1593229` | `/sN12VNcfHegBafs9ld5Nz7l/mK2X4MX4ldYGWvgDcU=` |
| 2 | Deploy Stateful Realm `r/.../streampay` | `1593241` | `91abCnf5Iis1hzTYsJE23mkt0NUCHdqEaEoalzBugnM=` |
| 3 | `CreateStream` (`0000001`: 2 GNOT, 24h, 10m cliff, cancelable) | `1593268` | `oeazrRMgkXk339hKrmQhWVyUruk0Lie68QJ+8sqqTIs=` |
| 4 | `CreateSplitStreams` (`0000002`, `0000003`: 3 GNOT 60/40 split, 7d) | `1593270` | `MC/UMWeFrBd7oEZtInk1C3mIH2asHZFPABLNaaZiQ4k=` |
| 5 | `TopUpStream` (`0000001`: +0.5 GNOT extending EndTime) | `1593272` | `MyRygmNIcwnPkONZ79PxQyDZLKNoFwAMeja8PKZubaA=` |

---

## Running Tests Locally

```bash
# Run all pure package and stateful realm tests (8/8 passing)
gno test -v ./p/streampay ./r/streampay
```

Test coverage includes:
- Overflow-safe `MulDivFloor`, cliff & linear vesting bounds, exact remainder-conserving splits, top-up end-time extension, SVG rendering.
- Full stream lifecycle: cliff rejection, unauthorized withdraw rejection, partial withdrawal, top-up extension, recipient transfer, final withdrawal down to `0 ugnot` bank dust.
- Atomic 60/40 split with odd `1 ugnot` remainder, mid-stream cancelation settlement, `BatchWithdraw`, non-cancelable stream protection, and all 4 `Render()` routes (`""`, `stream/{id}`, `addr/{address}`, `api/state`).

## License

MIT
