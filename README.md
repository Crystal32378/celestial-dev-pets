# Celestial Dev Pets — 日月地

Helios 日、Luna 月、Terra 地的角色聖經與靜態狀態原型，以及 Helios 的完整九狀態動畫 atlas。

> Unofficial fan-made experiment. Not affiliated with, endorsed by, or sponsored by OpenAI.

## 三隻本尊

| Helios 日 | Luna 月 | Terra 地 |
|---|---|---|
| ![Helios preview](previews/helios.png) | ![Luna preview](previews/luna.png) | ![Terra preview](previews/terra-display.svg) |

上方圖片是為 GitHub 顯示最佳化的角色預覽圖，不是 Codex 可直接安裝的動畫 atlas。

## Current status

**v0.1 — Character Bible / Static State Prototype（原始三隻角色研究）**

- 上方預覽圖與 v0.1 靜態狀態圖仍僅供角色設計、狀態參考與 renderer 原型使用。
- Luna 和 Terra 尚未完成可安裝的動畫 atlas。

**Helios v0.4 — 完整九狀態 atlas（本機 smoke test：PASS）**

- 完整 `1536 × 1872`、`8 × 9` 的 lossless RGBA WebP atlas 已通過技術與視覺 QA。
- Crystal 於 2026-07-12 以 `helios-smoke` 在本機驗證完整候選版本：idle 播放、雙向移動及回到 idle 正常，先前的消失現象未再出現；未觀察到裁切、錯列或閃爍。
- 詳見 [完整 atlas 最終 QA](phase4/helios/FINAL_QA.md) 與 [smoke 候選版本](phase4/helios/smoke-candidate/)；[早期部分 atlas 的 smoke test](phase2.5/helios-smoke/SMOKE_TEST.md) 是歷史紀錄，不代表完整 atlas 的結果。
- 這是已在本機驗證的實驗候選版本，不是正式發佈的安裝套件或 Marketplace 上架。

## 官方 Codex Pet Contract

依 OpenAI `hatch-pet` 的官方 contract：

- Atlas：`1536 × 1872`
- Grid：`8 columns × 9 rows`
- Cell：`192 × 208`
- PNG 或 WebP
- 透明背景
- 未使用格必須完全透明
- 不可加入標籤、格線、邊框、gutter 或格外陰影

本 repo 的 v0.1 3 × 3 靜態狀態圖與上述正式規格不同；Helios v0.4 的完整 atlas 則依此規格完成。完整依據見 [`CONTRACT.md`](CONTRACT.md)。

## v0.1 狀態原型

```text
0 1 2   idle / waiting / running
3 4 5   review / jumping / waving
6 7 8   failed / happy / glow
```

這組 v0.1 靜態原型的每個狀態只有一張姿勢，不是逐格動畫；不應與 Helios v0.4 完整 atlas 混淆。

## Roadmap

- [x] v0.1 — character bible and static state previews
- [x] v0.2 — Helios canonical character reference (`feat/helios-codex-pet`)
- [x] v0.3 — Helios single-row animation proof (`idle`, final acceptance: PASS)
- [x] v0.3.1 — Helios `running-right` proof (final acceptance: PASS)
- [x] v0.4 — full Codex-compatible 8 × 9 Helios atlas (local smoke test: PASS)
- [ ] v0.5 — Luna and Terra atlases
- [ ] v1.0 — validated installable pet packages

## 角色

### Helios 日
陽光開朗的算力太陽神。錯誤狀態：`timeout`。

### Luna 月
冷靜高效的夜班小編。錯誤狀態：`rate_limit`。

### Terra 地
穩重可靠的端側小地球。錯誤狀態：`out_of_memory`。

## License

Code and configuration files are provided under the MIT License. Visual assets remain experimental character-study material pending a dedicated asset license review.

## Phase 1 review package

The Helios canonical reference, six-frame idle proof, partial atlas, preview,
contact sheet, validator output, and QA record live under
[`phase1/helios/`](phase1/helios/). This is a review artifact, not an installable
complete pet; all non-idle rows are intentionally transparent.
