# TapeAudit — Proof-of-Storage for TapeRelay

**Live demo: https://fahad3235.github.io/tapeaudit/**

TapeAudit proves that TapeRelay storage nodes really keep the files they promise to store.

TapeRelay stores every file on nodes run by operators, and a file counts as stored once 2 nodes confirm. After that, nobody checks whether a node still has the file. TapeAudit sends random challenges: it picks a random chunk from a known public file, the node must answer with the chunk plus its Merkle proof path, and the auditor verifies the answer against the manifest root hash using SHA-256. Honest nodes build a trust score over repeated random challenges; cheating or slow nodes get flagged on a public scoreboard.

## What this site does

A working demo that runs entirely in your browser — no wallet, no keys, no OKB, no backend:

- **Real SHA-256 Merkle challenge simulator** — pick a file and a node, run 1 challenge or up to 50 rounds. The verification is real: a cheating node is caught because its computed root hash does not match the manifest root.
- **8 nodes, 5 files** — honest nodes, a slow node, an intermittent cheater, a premium node.
- **Live trust scoreboard** — searchable, sortable, with a node inspector, head-to-head comparison, and a trust-over-time chart.
- **Auto-Audit mode** — continuous random challenges with an adjustable latency budget.
- **Merkle leaf explorer** — lights green/red per challenge.
- **Audit history** — downloadable as JSON/CSV, with copyable proofs.
- **Code Lab** — copyable verifier/auditor/scoreboard code in Rust, TypeScript, JavaScript, and Python.

Open `index.html` in a browser, or serve the folder with any static server (for example `npx serve .`).

## Honest limits

- This is an **audit/challenge tool, not Filecoin-grade cryptographic proof**. A node could delete a file and fetch it from another node when challenged. Time limits, latency tracking, and repeated unpredictable challenges make that harder, but one check cannot prove a file will still be there tomorrow.
- Private encrypted files can only be audited by the owner who holds the key.
- TapeRelay is in test period (Alpha) with 5 official nodes; third-party nodes are not open yet. TapeAudit's full value arrives when third-party nodes open and operators earn BEM for storage.
- The scores and files in the demo are examples, labelled as such on screen.

## Links

- TapeRelay: https://www.taperelay.com/
- Developer guide: https://taperelay.com/developers
- Community examples: https://github.com/spongemochi/taperelay-community-examples
- TapeOut: https://tapeout.world (ecosystem)

## License

MIT — see `LICENSE`.

---

# TapeAudit — TapeRelay 存储证明

**在线演示：https://fahad3235.github.io/tapeaudit/**

TapeAudit 证明 TapeRelay 存储节点确实保存了它们承诺存储的文件。

TapeRelay 把每个文件存储在运营商运行的节点上，2 个节点确认即视为已存储。此后，没有人检查节点是否还保留着文件。TapeAudit 发送随机挑战：从已知公开文件中随机选取一个数据块，节点必须返回该数据块及其 Merkle 证明路径，审计方使用 SHA-256 对照清单根哈希验证答案。诚实节点在多次随机挑战中积累信任分数；作弊或缓慢的节点会被公开记分板标记。

## 本站功能

完全在浏览器中运行的工作演示——无需钱包、无需密钥、无需 OKB、无需后端：

- **真实的 SHA-256 Merkle 挑战模拟器**——选择文件和节点，运行 1 次或最多 50 轮挑战。验证是真实的：作弊节点会被发现，因为其计算出的根哈希与清单根哈希不匹配。
- **8 个节点，5 个文件**——诚实节点、缓慢节点、间歇作弊节点、高级节点。
- **实时信任记分板**——可搜索、可排序，带节点详情、节点对比和信任趋势图。
- **自动审计模式**——持续随机挑战，可调延迟预算。
- **Merkle 叶子浏览器**——每次挑战按绿/红点亮。
- **审计历史**——可下载 JSON/CSV，可复制证明。
- **代码实验室**——Rust、TypeScript、JavaScript、Python 四种语言的验证器/审计器/记分板代码，可直接复制。

在浏览器中打开 `index.html`，或用任意静态服务器托管本目录（例如 `npx serve .`）。

## 诚实说明

- 这是一个**审计/挑战工具，不是 Filecoin 级别的密码学证明**。节点可能删除文件，在被挑战时再从其他节点取回。时间限制、延迟追踪和反复随机挑战让这种行为更难，但一次检查无法证明文件明天还在。
- 私有加密文件只能由持有密钥的所有者审计。
- TapeRelay 处于测试期（Alpha），目前只有 5 个官方节点；第三方节点尚未开放。当第三方节点开放、运营商通过存储赚取 BEM 时，TapeAudit 的完整价值才会体现。
- 演示中的分数和文件均为示例，页面上有明确标注。

## 链接

- TapeRelay：https://www.taperelay.com/
- 开发者指南：https://taperelay.com/developers
- 社区示例：https://github.com/spongemochi/taperelay-community-examples

## 许可证

MIT——见 `LICENSE`。
