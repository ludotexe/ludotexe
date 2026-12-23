# Lucas Ribeiro Batista

**動くことを証明できるソフトウェアを作っています。AI エージェント用ツール、自動化、Web アプリです。**

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [日本語](README.ja.md)

当たり前に見える答えが間違っている問題が好きです。青と黄を平均しても、緑ではなく灰色になります。「完了」と言うエージェントが、本当に終えているとは限りません。私のプロジェクトはそこから始まります。

## プロジェクト

### [Pincelada](https://github.com/ludotexe/pincelada)

[![Pincelada](https://raw.githubusercontent.com/ludotexe/pincelada/main/assets/interface.jpg)](https://ludotexe.github.io/pincelada/)

写真を「番号どおりに塗る」下絵に変え、それぞれの色に必要な本物の絵の具の混ぜ方を計算します。知覚に基づく色空間（CIELAB、CIEDE2000）、顔料の物理モデル（クベルカ–ムンク）、輪郭の幾何計算を組み合わせ、すべてブラウザー内で動作します。サーバーもビルドも不要です。

**[ブラウザーで試す](https://ludotexe.github.io/pincelada/)**

### AI エージェント用ツール

| プロジェクト | 解決すること |
| --- | --- |
| [**Fëanor**](https://github.com/ludotexe/feanor) | 繰り返す作業に必要なのがスクリプト、スキル、エージェントのどれかを判断し、何も作らない場合と比較する |
| [**LeanForge**](https://github.com/ludotexe/leanforge) | コーディングエージェントに、完全で安全な最小限の変更を書かせる |
| [**Skill Nitpicker**](https://github.com/ludotexe/skill-nitpicker) | ほかのスキルを現実的な依頼でテストし、修正案を書く |
| [**Plumbline**](https://github.com/ludotexe/plumbline) | インターフェースにビジュアルの方向性を与え、実際のブラウザーで確認する |
| [**ELI5**](https://github.com/ludotexe/eli5) | 事実を確認したうえで、難しい話題をやさしく説明する |
| [**Launchpad**](https://github.com/ludotexe/launchpad) | リポジトリの実際の内容に合った README と CI を書く |

## 仕事の進め方

- **「完了」の前に証拠を。** 結果は、印象ではなく、テスト、情報源、または人が確認します。
- **うまくいく最も単純な方法を。** スクリプトで足りるなら、エージェントより優れています。
- **限界を明記する。** 各プロジェクトに、できないことと、まだテストしていないことを書いています。
- **設計段階からの安全性。** してはいけない操作の権限は、ツールに渡しません。

## 使っている技術

Python、RGSS、Arch Linux、HTML、CSS、SVG、GitHub Actions、Playwright。
