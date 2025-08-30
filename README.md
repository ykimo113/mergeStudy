# mergestudy
mergekit学習用ライブラリ

## セットアップ

このリポジトリをクローンした後、以下のコマンドを実行して、マージ対象のモデルと `mergekit` 本体をダウンロードしてください。

```bash
# mergekitのクローン
git clone https://github.com/arcee-ai/mergekit.git

# マージ対象モデルのクローン
# llm-jp-1.3b-1とllm-jp-1.3b-2に同じモデルをクローンしていますが、
# 実際には異なるモデルや同じモデルの異なるバージョンを配置してマージを試します。
git clone https://huggingface.co/llm-jp/llm-jp-1.3b-v1.0 llm-jp-1.3b-1
git clone https://huggingface.co/llm-jp/llm-jp-1.3b-v1.0 llm-jp-1.3b-2
```

## ファイル構成と説明

- `llm-jp-1.3b-1/`, `llm-jp-1.3b-2/`: マージ対象のモデル。Hugging Faceの `llm-jp/llm-jp-1.3b-v1.0` などを格納します。
- `mergekit/`: モデルマージツール `mergekit` のリポジトリ。
- `evol_merge_config.yaml`: `mergekit` の `evolve` 機能を使ってモデルをマージするための設定ファイルです。
- `et100.yaml`, `et100_metric.py`: マージ後のモデルの性能評価に利用するファイルです。
- `prompt_eval_llamacpp.txt`: `llama.cpp` を用いたモデル評価時のプロンプトを記載したファイルです。
