# RST rendering on Windows

WindowsでのRSTレンダリング
2つのWindowsツールを組み合わせると、変更内容をプレビューするのに役立ちます。

RSTファイル用のNotepad ++プラグイン
restview（RSTファイルのオンザフライレンダラ）
Notepad ++プラグインは、修正中のコードの補完と構文強調表示に役立ちます。 レストビューはRSTファイルをオンザフライでレンダリングします。つまり、RSTファイルの各変更をWebブラウザですぐに視覚化することができます。

Notepad ++のインストールは、プラグインのWebサイト（上記参照）で説明されています。

レストビューは以下のものでインストールできます：

python -m pip install restviewをインストールする
restview実行ファイルは、PythonのメインフォルダのScriptsフォルダにインストールされます。 レストビューは、HTMLブラウザを起動して、好みのWebブラウザでタブを開きます。

例：

あなたのローカルWikiリポジトリのルートフォルダにいる場合：

start \ python-folder \ Scripts \ restview common \ source \ docs \ common-wiki_editing_guide.rst