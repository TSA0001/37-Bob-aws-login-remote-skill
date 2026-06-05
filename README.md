# AWS Remote Login Skill for IBM Bob

IBM Bob からSSH先サーバーで `aws login --remote` を実行し、表示された認証URLと認証コード入力を扱うためのBob Skillです。

## 内容

- `.bob/skills/aws-remote-login/SKILL.md`: Bob Skill本体
- `docs/qiita-article.md`: Qiita投稿用の下書き

## 使い方

このリポジトリをBobで開くと、プロジェクトSkillとして `.bob/skills/aws-remote-login/SKILL.md` が利用できます。

Bobには、例えば次のように依頼します。

```text
SSH先でAWS remote loginして
```

Skillは次の順序で実行するように設計しています。

1. `ssh -tt` で `aws login --remote` を試す
2. URLがBobの画面に表示されない場合は `/tmp/aws-login-bob` 方式へ切り替える
3. 認証URLを人間に提示する
4. 人間が取得した認証コードをSSH先の待機中プロセスへ渡す
5. `aws sts get-caller-identity` で確認する
6. 一時ファイルを削除する

## 注意

認証URL、認証コード、SSHパスワード、AWSアカウントID、ARNなどは機密情報として扱ってください。

`.env` を使う場合も平文の秘密情報を置くことになるため、検証用途の一時的な緩和策として扱います。可能であればSSH公開鍵認証を使ってください。
