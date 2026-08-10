# zsh-git

oh-my-zsh の「git プラグイン」を、単体の zsh プラグインとして切り出したものです。
oh-my-zsh をフレームワークごと導入しなくても、好きなプラグインマネージャから git の省略コマンドを使えるようにするのが目的です。

パッケージは `git.plugin.zsh` 1 ファイルで、**関数 17 個**と**エイリアス 197 個**を提供します。

## インストール

よく使われるプラグインマネージャ向けの設定例を示します。
いずれもリポジトリの `*.plugin.zsh` を自動的に読み込みます。

zinit:

```zsh
zinit light Mekann2904/zsh-git
```

zplug:

```zsh
zplug "Mekann2904/zsh-git"
```

Antigen:

```zsh
antigen bundle Mekann2904/zsh-git
```

Sheldon:

```sh
sheldon add zsh-git --github Mekann2904/zsh-git
```

oh-my-zsh のカスタムプラグインとして使う場合は、`custom/plugins` 以下にクローンします。

```sh
git clone https://github.com/Mekann2904/zsh-git.git \
  ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-git
```

そのうえで `.zshrc` の `plugins=(...)` に `zsh-git` を追加してください。

## 提供するコマンド

以下は頻出の例です。
関数とエイリアスの全一覧は `git.plugin.zsh` を参照してください。

主な関数:

| 関数 | 働き |
| --- | --- |
| `current_branch` | 現在のブランチ名を返す |
| `git_main_branch` | リポジトリのデフォルトブランチ（main / master など）を推定する |
| `git_develop_branch` | develop 系ブランチ（dev / develop など）を推定する |
| `grename <old> <new>` | ブランチ名をローカルと origin で変更する |
| `gccd <url>` | リポジトリをクローンし、そのディレクトリへ移動する |
| `gdv [file...]` | `git diff -w` の結果を `view`（vim 読み取り専用）で開く |

主なエイリアス:

| エイリアス | 展開先 |
| --- | --- |
| `g` | `git` |
| `gst` | `git status` |
| `ga` | `git add` |
| `gaa` | `git add --all` |
| `gcmsg` | `git commit --message` |
| `gco` | `git checkout` |
| `gcm` | `git checkout $(git_main_branch)` |
| `gb` | `git branch` |
| `gd` | `git diff` |
| `glog` | `git log --oneline --decorate --graph` |
| `gl` | `git pull` |
| `gpr` | `git pull --rebase` |
| `gp` | `git push` |

## 出典とライセンス

本プラグインは [oh-my-zsh の git プラグイン](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/git)を元にしています。
oh-my-zsh プロジェクトは MIT ライセンスで配布されています。
