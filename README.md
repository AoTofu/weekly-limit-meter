# Weekly Limit Meter

Codex と Claude の週次制限を、入力した基準日時から7日間の単純な時間比率で表示するライトテーマのWebメーターです。

- Codex: 100% から 0% へ減少
- Claude: 0% から 100% へ増加
- 現在時刻に合わせて1秒ごとに更新
- 設定はブラウザの `localStorage` に保存
- 外部ライブラリ・サーバー通信なし
- スマートフォン対応

## GitHub Pages

このリポジトリは `.github/workflows/pages.yml` により、`main` ブランチへのpush時にGitHub Actionsから自動公開されます。

公開URL:

```text
https://aotofu.github.io/weekly-limit-meter/
```

Actions画面で `Deploy to GitHub Pages` が成功すると公開が完了します。

## 計算方法

```text
経過率 = (現在時刻 - 今週の開始日時) ÷ 7日 × 100
残り率 = 100 - 経過率
```

入力日時を基準として7日周期を繰り返します。実際のサービス利用量や公式APIとは連携しません。
