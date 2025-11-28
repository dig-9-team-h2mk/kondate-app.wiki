参考：https://www.kagoya.jp/howto/it-glossary/develop/githubflow/

<img width="1000" height="469" alt="image" src="https://github.com/user-attachments/assets/780ee2ab-9ca5-4cf8-b41b-dcb7f0d7d74f" />


# 各ブランチの役割

- main

デフォルトブランチ  
常にデプロイメント可能な状態で維持する。  

- feature/(Issue番号)-XXX

機能開発ブランチ  
イシュー番号を先頭につける。  

例）feature/12-login

- docs/(Issue番号)-XXX

ドキュメント作成ブランチ  
WikiやREADMEにドキュメントを記載するためのブランチ  

- bugfix/(Issue番号)-XXX

バグ対応ブランチ  
バグ報告があった時にそれの対応のために作る

# 新しいIssueの取り組み方

1. 取り組むIssueを探す 
1. ProjcetsタブからIn Progressに移す
1. 自分のPC上にて、メインブランチに移る　(`git checkout main`)
1. メインブランチを更新する（`git pull origin main`）
1. 作業用ブランチを作る（`git checkout -b feature/00-login`）
1. 開発！
1. プッシュ（`git push origin feature/00-login`）
1. 作業したブランチをプルリクエストを作成する
1. 誰かがレビューする
1. マージ！お疲れ様でした。

## これからやる作業が、それ以前に作ったファイルがないとできない？
事例：feature/12-XXXでリポジトリを作成して、プルリクエストを出した。→　feature/13-XXXのタスクはそのリポジトリがないとできない。

解決策１：レビュワーを催促する（一番確実）  
レビュワーに見てくれと言ってもらえれば大丈夫です（おそらく対応してくれます）  

解決策２：feature/12-XXXから、feature/13-XXXブランチを切る  
ブランチの切り方のイメージ  
```
---main
 |---feature/12-XXX
    |--feature/13-XXX
```
というような形で、もともと作業していたブランチから、これからやる作業ブランチを作ってもらってOKです。  
プルリクエスト自体は問題なく各ブランチごとに提出することができるので、  
作業が終わり次第、プルリクエストを出していただいて構いません！  

### お願い:プルリクエストに記載して欲しいこと
プルリクエストには下記の項目の記載があると助かります。
- 関連イシュー番号（#の後に番号をつけてください）
- やったこと・ユーザー視点でできるようになったことを簡単に（コミットメッセージでもわかるのでどちらでもOKです）

例
<img width="614" height="135" alt="スクリーンショット 2025-11-28 9 36 44" src="https://github.com/user-attachments/assets/e3ac629a-bcc3-426d-a826-86670ff3b21a" />


# コミットで気をつけること

- 自分が編集した、あるいは、意図的に追加・編集されたものだけをコミットしましょう
- コミットメッセージには次の内容を含めてください！
  - ユーザーができるようになったこと
  - 取り組んだこと
  - ファイルにどんな変更を加えたか


