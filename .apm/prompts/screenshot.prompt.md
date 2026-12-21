---
description: |
  ユーザーが撮影した macOS のスクリーンショットを解析する
---

## Screenshot

ユーザーが撮影した macOS のスクリーンショットを解析します。

### 使い方

```bash
/screenshot [オプション]
```

### オプション

- なし : 撮影方法の選択肢を Claude が示し、ユーザーが選んで撮影
- `--window` : ユーザーがウィンドウを指定して撮影した画像を解析
- `--full` : ユーザーが画面全体を撮影した画像を解析
- `--crop` : ユーザーが範囲を選択して撮影した画像を解析

### 基本例

```bash
# ユーザーが撮影したウィンドウを解析
/screenshot --window
「撮影した画面を解析して」

# ユーザーが撮影した範囲を解析
/screenshot --crop
「選択した範囲の内容を説明して」

# ユーザーが撮影した全画面を解析
/screenshot --full
「画面全体の構成を分析して」
```

### Claude との連携

```bash
# 特定の問題なし - 状況解析
/screenshot --crop
（Claude が自動的に画面の内容を解析し、要素や構成を説明）

# UI/UX の問題分析
/screenshot --window
「この UI の問題点と改善案を提案して」

# エラー解析
/screenshot --window
「このエラーメッセージの原因と解決方法を教えて」

# デザインレビュー
/screenshot --full
「このデザインを UX の観点から評価して」

# コード解析
/screenshot --crop
「このコードの問題点を指摘して」

# データ可視化の分析
/screenshot --crop
「このグラフから読み取れる傾向を分析して」
```

### 詳細例

```bash
# 複数の観点から分析
/screenshot --window
「この画面について以下を分析して：
1. UI の一貫性
2. アクセシビリティの問題
3. 改善提案」

# ユーザーが撮影した 2 枚を比較分析
/screenshot --window
# （before の画像を保存）
# 変更を加える
/screenshot --window
# （after の画像を保存）
「before と after の画像を比較して、変更点と改善効果を分析して」

# 特定要素にフォーカス
/screenshot --crop
「選択したボタンのデザインが他の要素と調和しているか評価して」
```

### 撮影の分担

`/screenshot` は撮影しない。撮影はユーザーが `screencapture` で行う。保存先の画像ファイルがあることを確かめてから Read で解析し、無ければ撮影を依頼する。

### 注意事項

- オプションを指定しない場合、以下の選択肢を提示してください：

  ```
  「どの方法でスクリーンショットを撮影しますか？
  1. ウィンドウを選択 (--window) → screencapture -W
  2. 画面全体 (--full) → screencapture -x
  3. 範囲を選択 (--crop) → screencapture -i」
  ```

- ユーザーが screencapture コマンドを実行した後に画像解析を開始してください
- 具体的な問題や観点を指定すると、より焦点を絞った分析が可能です
