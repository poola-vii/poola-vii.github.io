---
layout: page
title: poola-vii
---

Windows 向けの小さな常駐ユーティリティを、個人で作って無償で配っています（HamonPlayer には、PC 版といっしょに使うスマホ版（Android）もあります）。Android のアプリ「ねぇチャッピー」も配っています。このサイトは、正規の入手先・サポート窓口・利用条件・プライバシーの入口です。

English: [TwoTile](twotile/index.en.md) · [Nintimer](nintimer/index.en.md) · [HamonPlayer](hamonplayer/index.en.md) · [NeeChappy](https://github.com/poola-vii/NeeChappy/blob/main/README.en.md) · [AI Reviewed mark](ai-reviewed/?lang=en)

> **TwoTile・Nintimer・HamonPlayer を、無料の公開βとして公開しています。** 気づいたことがあれば、問い合わせ窓口からお知らせください。

## 公開者

| | |
|---|---|
| 公開者 | `poola-vii`（日本在住の個人） |
| 立場 | 法人ではありません。個人が余暇に作って無償で配っているものです |
| ソースコード | TwoTile・Nintimer・HamonPlayer は**非公開**です。配るのは実行できる形（Microsoft Store 版と、ポータブル版か setup.exe 版。HamonPlayer のスマホ版は APK）だけです。ねぇチャッピーは、オープンソースのアプリを変えて作ったもので、ソースも GitHub で公開しています |

Microsoft Store の掲載ページには、Microsoft の定めにより本人の氏名が表示されます。

## 製品

### [TwoTile](twotile/) — 公開β（無料）

ウィンドウをどこに置くか、考えなくて済むようにする常駐ソフトです。見えている必要があるのは**参照用と操作用の2枚**、という考えで作りました。作者が20年以上使ってきたものを、公開できる形に作り直しています。

[TwoTile について](twotile/)

### [Nintimer](nintimer/) — 公開β（無料）

発表中に、時間のことで気を取られないようにするタイマーです。投影する画面の隅に小さく重なり、時間が来ても音も点滅も出しません。開始時刻と終了時刻を入れておけば、開始を押す必要もありません。

[Nintimer について](nintimer/)

### [HamonPlayer](hamonplayer/) — 公開β（無料）

持っている曲を、置いておくだけで流し続けるプレイヤーです。何千曲もあると、気に入らない曲を消すか、星を付けたりプレイリストを作ったりして整理することになり、それが手間になります。HamonPlayer なら、気に入らない曲はスキップするだけで回ってきにくくなり、その整理は要りません。作者が約 20 年使ってきたものを、公開できる形に作り直しました。スマホ版（Android）では、PC の評価の高い曲を家の Wi-Fi でスマホへ持ち出して聴けます。

[HamonPlayer について](hamonplayer/)

### [ねぇチャッピー](https://github.com/poola-vii/NeeChappy) — Android（無料）

「ねえチャッピー」と呼びかけると、ChatGPT のアプリの音声モードを開く Android アプリです。呼びかけの聞き取りはスマホの中で行い、音声を外へ送りません。Huixiaqing Liu さんの GPTWake（Apache-2.0）を変えて作りました。**OpenAI とは関係のない、個人が作ったソフトです。**

画面が点いていて、ロックが外れているときだけ使えます。入れる前に、README の「先に知っておいてほしいこと」を読んでください。

[ねぇチャッピーについて（GitHub）](https://github.com/poola-vii/NeeChappy)

### [AI Reviewed マーク](ai-reviewed/) — 記事用（無料）

記事を公開する前に、どのAIが、いつ、何を確かめたかを1枚の画像にして、本文の最後に添えるマークです。正確さの保証ではなく、確認の記録です。画像はページの中で作り、入力した内容は外へ送りません。誰でも申請なしに使えます。

[AI Reviewed マークを作る](ai-reviewed/)

## 入手先

どれも無償です。

- **Microsoft Store 版（おすすめ）** — Microsoft がパッケージに署名するため警告が出ず、更新も Store が知らせます。**Smart App Control がオンの PC では、こちらをお使いください。**
- **ポータブル版（TwoTile・Nintimer）** — Store が使えない PC 向けです。インストールは要りません。**署名を付けていないため、初回起動時に警告が出ます。** GitHub Releases から配り、本物か確かめられるよう SHA-256 を載せます。
- **setup.exe 版（HamonPlayer）** — Store が使えない PC 向けです。インストールして使います（管理者の権限は要りません）。**署名を付けていないため、初めて実行するときに警告が出ます。** GitHub Releases から配り、本物か確かめられるよう SHA-256 を載せます。
- **スマホ版（HamonPlayer。Android）** — PC 版といっしょに使うアプリです。Google Play にはありません。GitHub Releases から APK を配り、本物か確かめられるよう SHA-256 を載せます。入れるときに、ブラウザなどに「この提供元のアプリを許可」を入れる必要があります。
- **ねぇチャッピー（Android）** — Google Play にはありません。[GitHub Releases](https://github.com/poola-vii/NeeChappy/releases) から APK を配り、本物か確かめられるよう SHA-256 を載せます。入れるときに、ブラウザなどに「この提供元のアプリを許可」を入れる必要があります。

## サポート

窓口は、TwoTile・Nintimer・HamonPlayer で共通の2つです。**おすすめは <https://github.com/poola-vii/support> です。** 投稿には GitHub のアカウントが要ります（無料で作れます）。GitHub のアカウントがない方は、メール（`poola.vii.support@gmail.com`）でも受け付けます。どちらの窓口でも、どのソフトのことか分かるように書いてください。

- 不具合の報告・使い方の質問・要望 — 上のリポジトリの Issues から、用意したフォームを選んでください
- 脆弱性の報告 — 同じリポジトリの Security タブから Private Vulnerability Reporting で送ってください。**公開の Issue には書かないでください**

**ねぇチャッピー**の問い合わせや不具合の報告は、[ねぇチャッピーのリポジトリの Issue](https://github.com/poola-vii/NeeChappy/issues) で受けます。できる範囲で応えますが、返事も直すことも約束できません。

## 文書

- [TwoTile の利用条件](twotile/terms.md)
- [TwoTile のプライバシーポリシー](twotile/privacy_policy.md)
- [TwoTile の第三者ライセンス](twotile/third_party_notices.md)
- [TwoTile の既知の制限](twotile/known_issues.md)
- [Nintimer の利用条件](nintimer/terms.md)
- [Nintimer のプライバシーポリシー](nintimer/privacy_policy.md)
- [Nintimer の第三者ライセンス](nintimer/third_party_notices.md)
- [Nintimer の既知の問題](nintimer/known_issues.md)
- [HamonPlayer の利用条件](hamonplayer/terms.md)
- [HamonPlayer のプライバシーポリシー](hamonplayer/privacy_policy.md)
- [HamonPlayer の第三者ライセンス](hamonplayer/third_party_notices.md)
- [HamonPlayer の既知の問題](hamonplayer/known_issues.md)
- [ねぇチャッピーのプライバシー（README の節）](https://github.com/poola-vii/NeeChappy#プライバシー)
- [ねぇチャッピーのライセンス（README の節）](https://github.com/poola-vii/NeeChappy#元のアプリとライセンス)
- [このサイトのプライバシーについて](privacy.md)
