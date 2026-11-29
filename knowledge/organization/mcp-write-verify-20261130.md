---
x-canabo-id: 01M8MH5SF2G5JMMRC28EQJ7T61
type: Concept
title: MCP書込検証エントリ 2026-11-30
generated:
  at: "2026-11-29T20:50:17Z"
  by: agent:rei-mcp-write-verify
x-canabo-kind: knowledge
---

## 要約

MCP の canabo_submit_entry がステージング実環境で Git 本体へ反映されることを確認するための検証エントリです。

## 前提・適用範囲

canabo ステージング検証用 Bundle の organization 配下を想定します。

## 知見・回避策

MCP 書込ツール経由の投稿が REST 投稿と同じ経路で処理されることを確認します。

## 根拠・観察条件

2026-11-30 のステージング MCP 書込実行検証で作成しました。
