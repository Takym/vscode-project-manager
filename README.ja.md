[![](https://vsmarketplacebadges.dev/version-short/alefragnani.project-manager.svg)](https://marketplace.visualstudio.com/items?itemName=alefragnani.project-manager)
[![](https://vsmarketplacebadges.dev/downloads-short/alefragnani.project-manager.svg)](https://marketplace.visualstudio.com/items?itemName=alefragnani.project-manager)
[![](https://vsmarketplacebadges.dev/rating-short/alefragnani.project-manager.svg)](https://marketplace.visualstudio.com/items?itemName=alefragnani.project-manager)

<p align="center">
  <br />
  <a title="Project Manager について" href="https://github.com/alefragnani/vscode-project-manager"><img src="https://raw.githubusercontent.com/alefragnani/vscode-project-manager/master/images/vscode-project-manager-logo-readme.png" alt="Project Manager のロゴ" width="70%" /></a>
</p>

[English](README.md) | [简体中文](README.zh-CN.md) | 日本語

# Project Manager 13.2 の更新内容

* **拡張機能 API** を公開しました。
* **サイドバー**に **Git ブランチ**を表示する様にしました。
* **アゼルバイジャン語**の翻訳を追加しました。
* **タグ機能**を改善しました。
* **自動検出されたプロジェクト**を改善しました。
* 再び完全なオープンソースになりました。
* **プロファイル機能**を追加しました。
* サイドバーで現在のプロジェクトを強調表示する様にしました。
* **Open VSX** に発行しました。
* **ガイド機能**を追加しました。
* **タグ**でプロジェクトを整理できる様になりました。
* **仮想ワークスペース**に対応しました。
* **ワークスペースの信頼**に対応しました。

# 支援

**Project Manager** は、**Visual Studio Code** 向けの拡張機能です。便利だと感じられましたら、ご支援よろしくお願いいたします。

<table align="center" width="60%" border="0">
  <tr>
    <td>
      <a title="Paypal" href="https://www.paypal.com/cgi-bin/webscr?cmd=_donations&business=EP57F3B6FXKTU&lc=US&item_name=Alessandro%20Fragnani&item_number=vscode%20extensions&currency_code=USD&bn=PP%2dDonationsBF%3abtn_donate_SM%2egif%3aNonHosted"><img src="https://www.paypalobjects.com/en_US/i/btn/btn_donate_SM.gif"/></a>
    </td>
    <td>
      <a title="GitHub Sponsors" href="https://github.com/sponsors/alefragnani"><img src="https://raw.githubusercontent.com/alefragnani/oss-resources/master/images/button-become-a-sponsor-rounded-small.png"/></a>
    </td>
    <td>
      <a title="Patreon" href="https://www.patreon.com/alefragnani"><img src="https://raw.githubusercontent.com/alefragnani/oss-resources/master/images/button-become-a-patron-rounded-small.png"/></a>
    </td>
  </tr>
</table>

# Project Manager

保存場所に関わらず、**プロジェクト**へのアクセスを簡単にします。_重要なプロジェクトを見失わなくなります_。

**プロジェクト**（**お気に入り**とも呼ばれます）を設定できる他、**Git** や **Mercurial**、**SVN**、**VS Code** フォルダ、**任意**のフォルダを自動検出できます。

**Project Manager** が提供する機能は例えば：

* 任意のフォルダやワークスペースを**プロジェクト**として保存できる。
* **Git** や **Mercurial**、**SVN** リポジトリを自動検出できる。
* **タグ**でプロジェクトを整理できる。
* プロジェクトを新しいウィンドウまたは同じウィンドウで開ける。
* <i>削除や改名</i>が行われたプロジェクトを特定できる。
* 現在のプロジェクトを示す**ステータスバー**。
* 専用の**サイドバー**。

# 機能

## 利用可能なコマンド

* `Project Manager: プロジェクトの保存` 現在のフォルダ・ワークスペースを新しいプロジェクトとして保存する。
* `Project Manager: プロジェクトの編集` プロジェクト設定（`projects.json`）を手動で編集する。
* `Project Manager: プロジェクトの一覧` 保存されたプロジェクトまたは自動検出されたプロジェクトを全て一覧表示し、開く。
* `Project Manager: プロジェクトの一覧 (新しいウィンドウ)` 保存されたプロジェクトまたは自動検出されたプロジェクトを全て一覧表示し、新しいウィンドウで開く。
* `Project Manager: タグによるプロジェクトの絞り込み` お気に入りのプロジェクトをタグで絞り込む。

## プロジェクトの管理

### プロジェクトの保存

名前を入力するだけで、現在のフォルダ・ワークスペースを**プロジェクト**として保存する事ができます。

![Save](docs/images/project-manager-save.png)

> <i>自動的に</i>名前を提案してくれます(*^^)v

### プロジェクトの編集

`projects.json` を **Code** 内で直接的に編集する事で、プロジェクト一覧を簡単にカスタマイズできます。`Project Manager: プロジェクトの編集` を実行すると、`projects.json` が開きます。以下は編集例です：

```json
[
    {
        "name": "Pascal MI",
        "rootPath": "c:\\PascalProjects\\pascal-menu-insight",
        "tags": [],
        "enabled": true,
        "profile": "Delphi"
    },
    {
        "name": "Bookmarks",
        "rootPath": "$home\\Documents\\GitHub\\vscode-bookmarks",
        "tags": [
            "Personal",
            "VS Code"
        ],
        "enabled": true,
        "profile": "VSCode"
    },
    {
        "name": "Numbered Bookmarks",
        "rootPath": "~\\Documents\\GitHub\\vscode-numbered-bookmarks",
        "tags": [
            "Personal",
            "VS Code"
        ],
        "enabled": false,
        "profile": "VSCode"
    }
]
```

> `~` や `$home` を用いる事ができ、これはホームディレクトリに置き換えられます。

> JSON ファイルは正しく記述してください。そうでなければ、**Project Manager** は設定ファイルを開く事ができず、次の様なエラーメッセージを表示します。その場合は「Open File」または「ファイルを開く」ボタンを押して修正してください。

![Corrupted](docs/images/project-manager-edit-corrupted-projectsJson.png)

## アクセス

### プロジェクト一覧から開く

プロジェクト一覧の中から開きたいプロジェクトを選んでください。

### 新しいウィンドウで開く

**プロジェクト一覧から開く**のと同様の手順で、**新しいウィンドウで開く**事もできます。

## キーボード操作

キーボードで操作する場合、特に _Vim_ に慣れている場合、独自のキー割り当てを用いてプロジェクト一覧を操作できます。

`when` に `"inProjectManagerList"` を指定してください。例えば：

```json
    {
        "key": "cmd+j",
        "command": "workbench.action.quickOpenSelectNext",
        "when": "inProjectManagerList && isMac"
    },
    {
        "key": "cmd+shift+j",
        "command": "workbench.action.quickOpenSelectPrevious",
        "when": "inProjectManagerList && isMac"
    },
    {
        "key": "ctrl+j",
        "command": "workbench.action.quickOpenSelectNext",
        "when": "inProjectManagerList && (isWindows || isLinux)"
    },
    {
        "key": "ctrl+shift+j",
        "command": "workbench.action.quickOpenSelectPrevious",
        "when": "inProjectManagerList && (isWindows || isLinux)"
    }
```

## リモート環境での作業

この拡張機能は、[リモート開発](https://code.visualstudio.com/docs/remote/remote-overview)に対応しています。必要に応じて使い方を選べます。

### リモート環境に接続しますが、殆どの作業はローカルで行います。

これは<i>通常</i>のシナリオです。拡張機能を使用するにあたって何か特別な事をする必要はありません。導入後直ぐに使えます。

ローカル環境にインストールされている場合、任意のコンテナ、SSH、WSL、コードスペースなどをお気に入りとして登録できます。それぞれ適切なアイコンが設定され、それを開くと VS Code は自動的にリモート環境に接続します。

_動作します。_

### 作業の殆どをリモートで行う場合はどうなるのでしょうか？

普段からリモート環境（SSH や WSL など）に接続し、そのリモート環境上のプロジェクトをお気に入りに登録したい場合や、リモート環境のプロジェクトを自動検出したい場合は、リモート向けの拡張機能を有効化する必要があります。

`ユーザー設定` に次の設定を追加してください。

```json
    "remote.extensionKind": {
        "alefragnani.project-manager": [
            "workspace"
        ]
    },
```

> 詳しくは、[VS Code の説明書](https://code.visualstudio.com/docs/remote/containers#_advanced-forcing-an-extension-to-run-locally-or-remotely)をご確認ください。

## 利用可能な設定

You can choose how your projects are sorted

* `Saved`: The order that you saved the projects
* `Name`: The name that you typed for the project
* `Path`: The full path of the project
* `Recent`: The recently used projects

```json
    "projectManager.sortList": "Name"
```

![List](docs/images/project-manager-list-sort-by-name.png)

* Choose if the project list must be grouped by its _kind_ (**Favorites**, **Git**, **Mercurial**, **SVN** and **VS Code**).

```json
    "projectManager.groupList": true
```

* Should the current project be removed from the list? (`false` by default)

```json
    "projectManager.removeCurrentProjectFromList": true
```

* Should identify _invalid paths_ on project list? (`true` by default)

```json
    "projectManager.checkInvalidPathsBeforeListing": false
```

* Should support symlinks on `baseFolders`? (`false` by default)

```json
    "projectManager.supportSymlinksOnBaseFolders": true
```

* Should show the parent folder info when projects with same name are detected? (`false` by default)

```json
    "projectManager.showParentFolderInfoOnDuplicates": true
```

* Filter Projects Through Full Path (`false` by default)

```json
    "projectManager.filterOnFullPath": true
```

* Custom projects file (`projects.json`) location

If you intend to _share_ projects between  **Stable** and **Insider** installations, or if you store your settings in different locations (cloud services), you can indicate an _alternative_ location (folder path) for the `projects.json` file.

```json
    "projectManager.projectsLocation": "C:\\Users\\myUser\\AppData\\Roaming\\Code\\User"
```

> You can use `~` or `$home` while defining the folder path. It will be replaced by your HOME folder.

* Automatic Detection of Projects (**Git** ![git](docs/images/ico_git_branch.png), **Mercurial** ![git](docs/images/ico_git_branch.png), **SVN** ![svn](docs/images/ico_svn.png) and **VSCode** ![vscode](docs/images/ico_file_code.png))

```json
    "projectManager.git.baseFolders": [
        "c:\\Projects\\code",
        "d:\\MoreProjects\\code-*",
        "$home\\personal-coding"
    ]
```
> Indicates folders or [glob patterns](https://code.visualstudio.com/docs/editor/glob-patterns) to search for projects

```json
    "projectManager.git.ignoredFolders": [
        "node_modules",
        "out",
        "typings",
        "test",
        "fork*"
    ],
```
> Indicates folders or [glob patterns](https://code.visualstudio.com/docs/editor/glob-patterns) to be ignored when searching for projects

```json
    "projectManager.git.maxDepthRecursion": 4
```
> Define how deeps it should search for projects

* Exclude the base folders themselves from the auto-detected projects list (`false` by default)

```json
    "projectManager.any.excludeBaseFoldersFromResults": true
```
> When enabled, the **Any** base folders configured in `projectManager.any.baseFolders` are not returned as projects themselves, only their matching subfolders are.

* Should ignore projects found inside other projects? (`false` by default)

```json
    "projectManager.ignoreProjectsWithinProjects": true
```

* Cache automatically detected projects (`true` by default)

```json
    "projectManager.cacheProjectsBetweenSessions": false
```

* Display the Project Name in Status Bar (`true` by default)

```json
    "projectManager.showProjectNameInStatusBar": true
```

* Open projects in _New Window_ when clicking in status bar (`false` by default)

```json
    "projectManager.openInNewWindowWhenClickingInStatusBar": true
```

* Indicates if the `New Window` command should open the project in current window, when empty (`always` by default)

  * `always`: Whenever you call the Open in New Window command, it will open in the current window, if empty
  * `onlyUsingCommandPalette`: Only open in the current window if you use the Command Palette
  * `onlyUsingSideBar`: Only open in the current window if you use the Side Bar
  * `never`: Works as today. The Open in New Window command will always open in New Window

```json
    "projectManager.openInCurrentWindowIfEmpty": "always"
```

* Indicates the list of tags you can use to organize your projects _(`Personal` and `Work` by default)_

```json
    "projectManager.tags": [
        "Personal",
        "Work",
        "VS Code",
        "Learning"
    ]
```

* Controls how tag groups in the Favorites view are expanded or collapsed, and whether their state is remembered (`startExpanded` by default)

  * `alwaysExpanded`: Tag groups are always expanded
  * `alwaysCollapsed`: Tag groups are always collapsed
  * `startExpanded`: Tag groups start expanded and remember your last expand/collapse state
  * `startCollapsed`: Tag groups start collapsed and remember your last expand/collapse state

```json
    "projectManager.tags.collapseItems": "startExpanded"
```

* Show the current Git branch name for projects (`"never"` by default)

```json
    "projectManager.git.showBranchName": "never"
```

Supported values:
- `"never"`: Never display the Git branch name
- `"onlyInSideBar"`: Display the Git branch name only in the Side Bar
- `"onlyInCommandPalette"`: Display the Git branch name only in the Command Palette
- `"always"`: Display the Git branch name in all locations


## Available Colors

* Choose the foreground color to highlight the current project in the Side Bar
```json
    "workbench.colorCustomizations": {
      "projectManager.sideBar.currentProjectHighlightForeground": "#e13015"
    }
```

## Side Bar

The **Project Manager** extension has its own **Side Bar**, with a variety of commands to improve your productivity.

![Side Bar](docs/images/vscode-project-manager-side-bar.png)

### Project Tags - View and Filter

Starting in v12.3, you can now organize your Projects with **Tags**.

You can define your custom tags (via `projectManager.tags` setting), define multiple **tags** for each project, and filter the projects based on their **tags**.

![Side Bar](docs/images/vscode-project-manager-side-bar-tags.gif)

## Extension API

If you are an extension developer and would like to interact with the **Project Manager** extension, you can use its public API.

First, you must add an `extensionDependencies` entry in your `package.json` file:

```json
  "extensionDependencies": [
    "alefragnani.project-manager"
  ],
```

Then, retrieve the extension instance with `vscode.extensions.getExtension("alefragnani.project-manager")` in your source code, to be able to use the methods that the extension exposes.

```ts
import { ProjectManagerPublicApi } from './api/projectManager/api';

async function useProjectManagerApi() {
    const projectManagerApi = <ProjectManagerPublicApi>vscode.extensions.getExtension('alefragnani.project-manager')?.exports;

    await projectManagerApi.saveProject("My Project", "/path/to/project", ["work"], "Default");
}
```

The contract is defined at [/api/api.d.ts](/api/api.d.ts).

> More details on [VS Code Extension API reference](https://code.visualstudio.com/api/references/vscode-api#extensions)

## Installation and Configuration

You should follow the official documentation to:

- [Install the extension](https://code.visualstudio.com/docs/editor/extension-gallery)
- [Modify its settings](https://code.visualstudio.com/docs/getstarted/settings)

# ライセンス

[GPL-3.0 with VS Code Extension Host API Exception](LICENSE.md) &copy; Alessandro Fragnani
