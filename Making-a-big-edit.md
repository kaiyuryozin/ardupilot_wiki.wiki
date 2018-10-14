# Making a big edit
大きな編集をする
既存のページを大幅に編集する必要がある場合は、ここをクリックしてください。あなたの変更をビルドしてテストし、あなたの要求に従ってください。

注記

既にGitを使用していた場合は、fork、plugin、submitモデルが使い慣れているはずです。そうでない場合は、フォーク、分岐、コミット、プッシュ、リベースなどの基本的な概念を学ぶ必要があります。

別のGUIとコマンドラインツールであるGit / Githubを使用するにはいくつかの方法があります。コマンドラインでGitを操作する典型的なプロセスは次のとおりです：

docs repoをフォークします（まだ行っていない場合）。

「フォーク」は、自分のアカウントにリポジトリをコピーするGitHubの用語です。フォークされたリポジトリは元のプロジェクトに関する情報を保持しているので、そこから更新を取得できます。プロジェクトに貢献したい場合は、ardupilot_wikiリポジトリの独自のフォークを作成する必要があります。

メインリポジトリをforkするには：

Githubにログインし、github.com/ArduPilot/ardupilot_wikiにアクセスしてください。

右の「フォーク」ボタンをクリックし、指示に従ってください：

../_images/APM-Git-Github-Fork-300x64.jpg
アカウント内のリポジトリにいるとき：//github.com/YOURID/ardupilot_wiki

リポジトリのフォークをローカルマシンにクローン：

git clone https://github.com/YOURID/ardupilot_wiki.git
"上流"と呼ばれる "リモート"を追加して、ArduPilot wikiリポジトリを追跡します：

リポジトリは追跡中です

    cd ardupilot_wiki
git remote -v
少なくとも「起源」は、あなたの地元のレポがgithub.comのあなたのフォークを追跡していることを意味するはずです。

起源https://github.com/YOURID/ardupilot_wiki.git（フェッチ）
起源https://github.com/YOURID/ardupilot_wiki.git（プッシュ）
「上流」と呼ばれる更新プログラムを取得するには、ArduPilotのメインウィキリポジトリを追跡する必要があります

git remote add upstream https://github.com/ArduPilot/ardupilot_wiki.git
「上流」のリポジトリが参照されていることを確認します。

git remote -v
「上流」リポジトリは、リモートリポジトリリストの一部でなければなりません：

起源https://github.com/YOURID/ardupilot_wiki.git（フェッチ）
起源https://github.com/YOURID/ardupilot_wiki.git（プッシュ）
上流https://github.com/ArduPilot/ardupilot_wiki.git（フェッチ）
上流https://github.com/ArduPilot/ardupilot_wiki.git（プッシュ）
ローカルクローンにブランチを作成して交換

git checkout -b hgw_my_well_named_branch
必要な変更を行い、ローカルでテストします。

変更を追加してコミットします。

gitはthe_name_of_file_you_changed.rstを追加します
git commit -m "変更の簡単な説明"
フォークをマスターの最新バージョンにリベースし、コミットをフォークにプッシュします。

git fetch上流のマスター
git rebase upstream / master
git push origin hgw_my_well_named_branch
GitHubのWebページでクローンのリポジトリを開き、GitHubでプルリクエストを作成します。フォーク/ブランチからardupilot_wiki / masterリポジトリにプルします。 GitHub for Windowsクライアントを使用している場合は、ここをクリックしてリポジトリに移動し、「github」（このコミットをgithub.comで表示）ボタンをクリックします。

../_images/PullRequest_OpenWikiCloneOnGitHubWebPage.png
Webページのページで、「プルリクエスト」タブページを選択し、緑色の「新規プルリクエスト」ボタンを選択します。

../_images/PullRequest_InitiateWikiPullRequest.png
比較は、ardupilot_wiki：masterと、そのフィーチャー用に作成した新しいブランチの間で行う必要があります。 Webサイトはおそらくあなたのクローンのマスターブランチと同義ではないので、「比較」コンボボックスをクリックして正しいブランチに変更してください：

../_images/PullRequest_InitiateWikiPullRequest2.png
変更のリストを確認し、「プルリクエストを作成」を押してください。