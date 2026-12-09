# PLaMo 3 Translate × PDFMathTranslate-next (Google Colab)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/aqiq-marine/colab-translate/blob/main/plamo3_pdfmathtranslate_colab.ipynb)

PLaMo 3 Translate を使って、論文などの PDF を Google Colab 上で翻訳するためのノートブックです。PDFMathTranslate-next を PDF の解析・レイアウト保持・翻訳結果の PDF 出力に利用し、翻訳モデルは Hugging Face からダウンロードして Colab 上で動かす構成です。

## 使い方

1. 上の **Open in Colab** バッジをクリックします。
2. Colab の「ランタイム」→「ランタイムのタイプを変更」から GPU を選択します。
3. ノートブックを先頭から順に実行します。
4. Hugging Face CLI (`hf download`) でモデルをダウンロードします。
5. 翻訳したい PDF をアップロードします。
6. 翻訳処理が完了すると、生成された PDF をダウンロードできます。

## 使用モデル

既定では次のモデルを使用します。

- [pfnet/plamo-3-translate-0.8b](https://huggingface.co/pfnet/plamo-3-translate-0.8b)

ノートブックの `MODEL_ID` を変更することで、利用するモデルを切り替えられます。大きなモデルほど多くの GPU メモリを必要とします。

## 構成

- **PLaMo 3 Translate**: テキスト翻訳
- **PDFMathTranslate-next**: PDF の解析と翻訳結果の PDF 生成
- **Hugging Face Hub CLI**: モデルのダウンロード
- **Google Colab**: GPU 実行環境

## 注意事項

- GPU が割り当てられた Colab ランタイムが必要です。利用可能な GPU や VRAM は Colab のプラン・割り当て状況によって異なります。
- モデルの初回ダウンロードには時間がかかります。また、モデルの利用条件がある場合は Hugging Face 側で確認してください。
- Colab のランタイムが切断・リセットされると、ローカルに保存したモデルや作業ファイルが失われる場合があります。
- vLLM と PLaMo 3 Translate の互換性、および PDFMathTranslate-next の API は更新される可能性があります。実行時にエラーが発生した場合は、各プロジェクトの最新ドキュメント・リリースを確認してください。

## 関連プロジェクト

- [PLaMo 3 Translate](https://huggingface.co/pfnet/plamo-3-translate-0.8b)
- [PDFMathTranslate-next](https://github.com/PDFMathTranslate-next/PDFMathTranslate-next)
- [Hugging Face Hub](https://huggingface.co/docs/huggingface_hub/guides/cli)
- [vLLM](https://docs.vllm.ai/)
