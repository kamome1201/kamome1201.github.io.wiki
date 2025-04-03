Welcome to the kamome1201.github.io wiki!
This wiki is mainly described about errors to build for MYSELF.

# Some Problems Jekyll -> multi-language-al-folio

see 
 * [multi-language-al-folio (official)](https://github.com/george-gca/multi-language-al-folio?tab=readme-ov-file#installing-and-deploying)
 * [Step by Step チュートリアル](https://jekyllrb-ja.github.io/docs/step-by-step/01-setup/)
 * [How to Create a Static Website with Jekyll](https://www.taniarascia.com/make-a-static-website-with-jekyll/)

Now, we can deploy from the local repository through docker.
 * [multi-language-al-folio](https://github.com/george-gca/multi-language-al-folio/blob/main/INSTALL.md#deployment)
 * web site of the local repository will be shown in virtual such as "http://0.0.0.0:8080/", which is depend on the terminal result.
![localhost](https://github.com/kamome1201/kamome1201_wiki_support/blob/main/multi-language-al-folio_images/where_localhost_address.png)
<br>
To be honest, the process of investigating jekyll, ruby, gem, bundle, etc. is wasted.
I had to just work along with above the how to use the template document.

# How to commit and push to git remote repository
<br>**what have I struggled with?**<br>
see 
 * [ローカルファイルをGithubにアップロードする手順](https://zenn.dev/toshihide2000/articles/d0c99f96e2706a)
 * After commit, check the tab of "Action" on the repository page of the git-hub.
 * Click the "Deploy site"

 * Wait for finishing workflow such as "init" (this is depend on the name which you set; ex. "git commit -m "init""), about 5 min. more.
 * visit site "https://kamome1201.github.io/" and check your push as intended.

# Upgrade impact form [jekyll-multiple-languages-plugin](https://github.com/kurtsson/jekyll-multiple-languages-plugin) to [jekyll-polyglot](https://github.com/untra/polyglot).
 * Explanation of Upgrade is [here (multi-language-al-folio)](https://github.com/george-gca/multi-language-al-folio/blob/main/UPGRADING.md)

# Lacks of change lines with the [commit history](https://github.com/kenji-fukushima-lab/kenji-fukushima-lab.github.io/commits/main/)
1. _includes/reading_time.liquid
There is no file in new version multi-lungage-folio with polyglot

![localhost](https://github.com/kamome1201/kamome1201_wiki_support/blob/main/multi-language-al-folio_images/Change_about_reading_time_liquid.png)
<br>
This doesn't cause problems so far.

 # Done as commit history: caa821a58b21f60c10c5ba4dd981f9f36e40b2c9 
Commits on Jan 18, 2024

# Reconstruct form original website appearance and files
I guess following commit history is difficult and troublesome.
Then, I would like to reconstruct new website form original one's appearance and files.
below is a checklist for modifying.

1. _bibliography 👍 
2. _config.yml 👍 
 - /_config.yml
 - google_analytics cannot change yet
 - google_site_verification cannot change yet
3. _data 👍 
 - _data/socials.ymlの詳細については後で先生に記入していただく
4. _includes 👍 
 - _data/scriptsにはanalytics.liquid, misc.liquid mermaid.liquid1ファイルなど１０個のファイルがあるが、新しいバージョンにはscriptsフォルダがない。
5. _layouts 👍 
 - _layouts/default.liquidファイルの最後あたり
    {% include scripts/jquery.liquid %}
    {% include scripts/bootstrap.liquid %}
    {% include scripts/masonry.liquid %}
    {% include scripts/mermaid.liquid %}
    {% include scripts/misc.liquid %}
    {% include scripts/badges.liquid %}
    {% include scripts/mathjax.liquid %}
    {% include scripts/analytics.liquid %}
    {% include scripts/progressBar.liquid %}
    {% include scripts/wechatModal.liquid %}
　　の記述があるが、前述の通り新しいwebにはscriptsフォルダがない
6. _news 👍 
 - 新しいバージョンでは、言語ごとにannounceファイルが設定されている
7. _pages 👍 
 - /us_en, /jpの中にoutreach.mdを追加するとエラー<br>
Liquid Exception: Liquid syntax error (line 1): Unknown tag 'translate_file' in _pages/ja/outreach.md
jekyll-1  | bundler: failed to load command: jekyll (/usr/local/bundle/bin/jekyll)
jekyll-1  | /usr/local/bundle/gems/liquid-4.0.4/lib/liquid/document.rb:23:in 'Liquid::Document#unknown_tag': Liquid syntax error (line 1): Unknown tag 'translate_file' (Liquid::SyntaxError)
<br>
 - ドキュメントを定義しているであろうリキッドファイルにまず”outreach.md”を記述する必要がありそう。
<br>
 - 例えばproject.mdファイルのyamlヘッダー部にはdisplay_categories: [research] という記述がある。これは [research, work, fun] と言う /_data/en-us/strings.yml　の記述とリンクしている。

8. _plugins 👍 
 - rubyのファイルが３つほど増えている。文字通りプラグインの設定であろう。
9. (新)_posts 👍 
 - 新しいバージョンにしかない。Webページのブログタブに反映される内容。Webサイトのおおよそが完成するまではそのままでよいと思う。
10. _projects
 - 新旧どちらもファイル配置構造が似ているが、旧バージョンの内容をコピペするとエラー。<br>
{% translate_file _projects/1_project.md %}をカットすると通るが、内容がおかしいので別ファイルも修正の必要がある。
 - _必ずしもprojectsフォルダの中のenフォルダとjpフォルダに振り分ける必要なし。直接_projectsフォルダに入れても良さそう。
 - しかし旧バージョンを踏襲して振り分けることにする。

11. _sass　👍 ：Jekyll サイトで使用する CSS のスタイル を管理するためのディレクトリ
12. _scripts　👍 ：通常はjekyll サイトの開発やデプロイを自動化するためのスクリプト を格納するディレクトリらしい。触らない。
13. _site　👍 ：デプロイ時に使用するファイル、他の設定ファイルによって自動的に生成されるようなので触らない。
14. (old)_profiles
 - 新版では_profilesはない。代わりにこの内容は/Users/yusukeasaka/github_work/kamome1201.github.io/_pages/en-us/profiles.mdに記述される。
 - 記述してみたが変わらない？わからん
15. assets 👍 
16. bin
17. CONTRIBUTING.md
18. CUSTOMIZE.md　⛳️カスタマイズする際の説明。
19. docker-compose-slim.yml　👍 ：変更必要なし
20. docker-compose.yaml　👍 ：変更必要なし
21. Dockerfile　👍 ：変更必要なし
22. FAQ.md　👍 ：変更必要なし
23. Gemfile　👍 ：変更必要なし
24. Gemfile.lock　👍 ：変更必要なし
25. INSTALL.md　👍 ：変更必要なし
26. lighthouse_results　👍 ：変更必要なし
27. readme_preview　👍 ：変更必要なし

# Where is the settings about email and RSS-Feed icons
- _data/socials.yml

# Where is this script about footer?
![image](https://github.com/user-attachments/assets/6f17a862-c548-4190-be9d-66fc59a85f73)
- _data/en-us/strings.yml
- _data/socials.yml

# How to Custom?
- [custom.md](https://github.com/george-gca/multi-language-al-folio/blob/main/CUSTOMIZE.md)

# トップ画像の画素が粗い？
- _pages/en_us/aboud.mdかと思ったら違った。_includes/_layouts/about.liquidファイルで'/assets/img/00_tiles.png'と設定している。
- [ChatGPT先生との相談はここ](https://chatgpt.com/c/67e62812-d3e4-800b-8c56-8e7959e36d5a)

- _config.ymlファイルには画像表示全般に関わる設定があった。結論から言うとこの_config.ymlファイル内imagemagickの設定がオンになっているから画像が荒い。
- imagemagickはユーザから[問題の指摘](https://github.com/alshedivat/al-folio/issues/537)があり、改善として実装されたよう。公式からは使用が推奨されている。
- 他にもlazy_loading_imagesという画像表示遅延の設定があり（きっとどこかで定義しているかインクルードしている？）オンになっている。こちらは画像粗さには関係なかった。

# ローカルで実行する時の備忘録
- remoteレポジトリからクローンしたlocalレポジトリにおいてテストしたいとき、ターミナルで以下を実行
```
$pwd
/Users/yusukeasaka/github_work/kamome1201.github.io
Desktop docker を起動
$docker compose pull
$docker compose up
```
- Ctrl + C で実行を終える
  
# Tips for myself, Which file should I revise if it's wrong?

- when the tab is wrong, so fix it, or you want add or reduce tab menu.  
  -> change directory to _pages/en-us or _pages/ja and the top yml part, Front Matter（フロントマター） is make definitions about menubar.

- when we want to add new member profiles.  
  -> you must change 3 points to make changes such as, _pages/en-us/people_pages/?????.md,  _pages/jp/people_pages/?????.md, assets/img/people/?????.png