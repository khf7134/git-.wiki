最初にやること
git pull origin master

ブランチをつくる
git branch ~~
git checkout ~~
or
git checkout -b

ファイルにて作業

ファイルをインデックス(仮置場的なもの)に追加
git add ファイル名

インデックスにあるファイルをリポジトリに対して追加
git commit -m "コメント"

git statusで確認

リモートリポジトリに追加
git push origin master

終わり

ローカルのブランチを統一する場合
git checkout master<-元ブランチ
git merge 追加したいブランチ名

これをリモートリポジトリに入れる場合
git push origin master

ブランチの削除
git branch -d 消したいブランチ名

commit ミスった時のコマンド
git reset -soft HEAD^

現在のブランチに対して他のブランチで行った変更を取り込むために使うコマンド
git merge bug-fix

ローカルリポジトリのmasterブランチにリモートリポジトリoriginのmasterブランチを取り込む時
git checkout master
git pull origin master