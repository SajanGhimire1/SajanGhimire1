# Sajan Ghimire

Cybersecurity researcher based in Nepal.  
Focused on memory safety, defensive tooling, and coordinated vulnerability disclosure.

[LinkedIn](https://www.linkedin.com/in/54j4n/) · [Medium](https://medium.com/@inksecghiwir3) · [X / Twitter](https://x.com/QuietEcho18)

---

## Open Source Contributions

| Repository | Merged | Focus |
|---|---|---|
| [microsoft/msphpsql](https://github.com/microsoft/msphpsql) | 1 | C/C++ memory safety (encoding conversion) |
| [meta/astryx](https://github.com/meta/astryx) | 10 (+1 co-authored) | CLI hardening, security scripts, pre-review scanner |

### Highlights

- **[microsoft/msphpsql#1555](https://github.com/microsoft/msphpsql/pull/1555)** — Fixed a NULL pointer dereference in `SystemLocale::NextChar()` and uninitialized pointer return in `IConvCachePool::Borrow()` on failed allocation. Merged into `microsoft:dev` (`b3e4bf2`).
- **[meta/astryx](https://github.com/meta/astryx/pulls?q=is%3Apr+author%3ASajanGhimire1+is%3Amerged) (Security & Hardening)** — Hardened `prune-branches` against option injection and fail-open errors; restricted `shadcn-registry` checks so only Astryx packages run install scripts with a filtered environment; used `pathToFileURL` in `importTemplateModule`.
- **[meta/astryx#14041](https://github.com/meta/astryx/pull/14041)** *(co-authored via [#13996](https://github.com/meta/astryx/pull/13996))* — Added regex literal recognition to the pre-review code scanner so quotes and backticks inside regexes do not break Effect/component body scanning.

### All Merged PRs

#### microsoft/msphpsql

| PR | Change | Date |
|---|---|---|
| [#1555](https://github.com/microsoft/msphpsql/pull/1555) | fix(localization): critical memory safety bugs in encoding conversion | Feb 11, 2026 |

#### meta/astryx

| PR | Change | Date |
|---|---|---|
| [#15732](https://github.com/meta/astryx/pull/15732) | fix(cli): wrap ancestor `realpathSync` in `ProtectionSourceError` for staged `.hgignore` | Dec 29, 2026 |
| [View](https://github.com/meta/astryx/pulls?q=is%3Apr+author%3ASajanGhimire1+is%3Amerged+preflight) | fix(cli): scope `--version --json` preflight to root args | Dec 28, 2026 |
| [View](https://github.com/meta/astryx/pulls?q=is%3Apr+author%3ASajanGhimire1+is%3Amerged+verify-published) | fix(npm): cancel non-200 response bodies and validate CLI flags in `verify-published` | Dec 7, 2026 |
| [View](https://github.com/meta/astryx/pulls?q=is%3Apr+author%3ASajanGhimire1+is%3Amerged+requireUnitRun) | fix(release): paginate workflow job lookups and validate cut SHA in `requireUnitRun` | Dec 7, 2026 |
| [View](https://github.com/meta/astryx/pulls?q=is%3Apr+author%3ASajanGhimire1+is%3Amerged+sampleThrough) | fix(scripts): await action outcome in `sampleThrough`, validate `index.json` directly, and add Safari check tests | Dec 5, 2026 |
| [#14041](https://github.com/meta/astryx/pull/14041) | fix(scripts): recognize regex literals in the pre-review scanner (co-authored, carried from #13996) | Nov 30, 2026 |
| [View](https://github.com/meta/astryx/pulls?q=is%3Apr+author%3ASajanGhimire1+is%3Amerged+importTemplateModule) | fix(cli): use `pathToFileURL` in `importTemplateModule` | Nov 27, 2026 |
| [View](https://github.com/meta/astryx/pulls?q=is%3Apr+author%3ASajanGhimire1+is%3Amerged+same-line) | fix(scripts): harden pre-review Effect body scan, same-line ref checks, and changeset advice | Nov 27, 2026 |
| [View](https://github.com/meta/astryx/pulls?q=is%3Apr+author%3ASajanGhimire1+is%3Amerged+prune-branches) | fix(scripts): harden `prune-branches` against option injection and fail-open errors | Nov 24, 2026 |
| [View](https://github.com/meta/astryx/pulls?q=is%3Apr+author%3ASajanGhimire1+is%3Amerged+shadcn-registry+filtered) | fix(shadcn-registry): the registry check lets only Astryx's own packages run install scripts, and gives `shadcn add` a filtered environment | — |
| [#13673](https://github.com/meta/astryx/pull/13673) | fix(shadcn-registry): harden `verify-full-catalog` for Windows and CLI flags | — |

### Other Public Activity

| Item | Status | Summary |
|---|---|---|
| [oven-sh/bun#34139](https://github.com/oven-sh/bun/issues/34139) | Duplicate | Windows crash report in `FastStringifier` / `JSONObject` (triaged under [#29412](https://github.com/oven-sh/bun/issues/29412)) |
| [microsoft/AntiSSRF#20](https://github.com/microsoft/AntiSSRF/pull/20) | Closed | Submitted DNS rebinding (`TOCTOU`) test case |

---

## Security Research & Acknowledgements

| Organization | Acknowledgement | Date |
|---|---|---|
| **Cambridge University Press** | [Security Acknowledgement / Hall of Fame](https://www.cambridge.org/legal/security-and-vulnerability-disclosure-policy/acknowledgement) — Account Takeover via Unverified Email Change | Jun 2025 |
| **Esri (PSIRT)** | `PSIRT-5981` — Stored HTML injection in Profile Name rendered in notification emails | Oct 2025 |
| **Etherscan** | [Bug Bounty Hall of Fame](https://etherscan.io/bugbounty) | — |

### Conferences & Writeups

- **BlueHat Asia 2026 (Singapore)** — Approved attendee (MSRC invitation, Sep 2026)
- **Black Hat Europe 2025** — Student Scholarship Pass recipient (Dec 2025)
- **Medium / Pentester Nepal** — [My Bug Reporting Experience on Facebook](https://medium.com/pentesternepal/my-bug-reporting-experience-on-facebook-6d9774c6409a)