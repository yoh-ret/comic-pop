# COMIC POP! — Prompt Studio

**Make your character pop!**  
American comic-inspired prompt maker for NovelAI & PixAI, by YohLet Studio.

[Open COMIC POP!](https://yoh-ret.github.io/comic-pop/)

Version: **0.3.1** · 日本語 / English · Mobile-friendly

## 日本語

アメコミ風の背景、コマ割り、効果線、描き文字、配色を組み合わせる画像生成用プロンプトメーカーです。普段のキャラクターや作風に演出を追加できます。

- 28種類のシーン・86種類の動作／ポーズ
- 31種類の基本効果音と自由入力
- 9種類の配色（指定なしを含む）
- NovelAI / PixAI向け出力、重みの個別調整
- お気に入りの保存・呼び出し・複製・名前変更・削除
- 現在のレシピとお気に入りのJSON入出力

### 使い方

1. ジャンル、シーン、動作、配色を選びます。
2. 効果音を選び、必要なら詳細設定でタグと重みを調整します。
3. NovelAIまたはPixAIを選択し、生成されたプロンプトをコピーして画像生成サービスに貼り付けます。
4. 気に入った設定はお気に入りに保存し、JSONでバックアップできます。

### 注意点

- 画像生成機能やAPI連携は含みません。非公式の独立ツールです。
- タグの効果、描き文字の精度、ポーズの再現性はモデルやSeed、既存プロンプトによって異なります。
- 描き文字を使用する場合は既存のUC/Negativeや自動品質タグの `text` / `no text` との競合に注意してください。
- PixAIの括弧形式は段階的な強調であり、NovelAIの数値重みと同じ倍率を保証しません。
- 設定はブラウザのローカルストレージに保存されます（利用可能な場合）。別端末や別ブラウザには自動同期されません。JSONには既存の作風・キャラクタープロンプトも含まれるため、共有前に内容を確認してください。

## English

Create American comic-inspired backgrounds, panel layouts, graphic effects, lettering and color palettes for your own character illustrations.

- 28 scenes, 86 actions/poses, 31 built-in sound effects plus custom lettering
- 9 palette choices (including no color specification)
- NovelAI and PixAI prompt formats with separate weight controls
- Named favorites: save, load, duplicate, rename and delete
- JSON import/export for recipes and favorites

### How to use

1. Choose a genre, scene, action and palette.
2. Select lettering and optionally fine-tune tags and weights in Advanced settings.
3. Choose NovelAI or PixAI, then copy the prompt into your image generator.
4. Save your favorite recipes and back them up with JSON.

### Notes

This is an unofficial standalone prompt tool, not an image generator. It does not connect to image-generation APIs. Results vary with the model, seed and existing prompt. For lettering, check for conflicting `text` / `no text` quality or negative tags. PixAI bracket emphasis is not equivalent to NovelAI numerical weights.

Settings and favorites are stored locally in your browser when supported; they are not synced across devices. Exported JSON may include your original character/style prompts, so review it before sharing.

## Technical notes / 技術情報

Standalone HTML, CSS and JavaScript. No external library or server required.

iPhoneでのJSONファイル入出力と永続保存は公開環境で確認予定です。  
JSON file import/export and persistent storage on iPhone remain to be verified on the hosted page.

## Credits

YohLet Studio. NovelAI and PixAI are independent services and are not affiliated with this project.

## 利用条件 / Terms & Privacy

- [利用条件 / Terms of Use](./TERMS.md)
- [プライバシー / Privacy](https://yoh-ret.github.io/comic-pop/terms.html#privacy-ja)
- [English terms and privacy](https://yoh-ret.github.io/comic-pop/terms.html#terms-en)

The repository is public for viewing and forking under GitHub's terms; no general open-source redistribution license is granted.
