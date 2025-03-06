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
 * [ローカルファイルをGithubにアップロードする手順]8https://zenn.dev/toshihide2000/articles/d0c99f96e2706a)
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

 # Done: caa821a58b21f60c10c5ba4dd981f9f36e40b2c9 
Commits on Jan 18, 2024