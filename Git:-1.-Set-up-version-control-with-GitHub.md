Rule of content workflow number 4: We need to be orderly hoarders. To do that, we use Github. And while it looks scary, it isn’t that hard to learn.

1. Install Git on your computer. You can get the [Windows installer here](https://git-scm.com/download/win) and the [OS X installer here](https://git-scm.com/download/mac). If you’re on Linux, I’ll assume you know what you’re doing.
2. Go to github.com
3. Set up an account
4. Download a Git desktop client
   1. [GitHub desktop client](https://desktop.github.com/)
   2. [GitKraken](https://www.gitkraken.com/) (if this option is chosen, Git doesn't need to be installed)
   3. [Visual Studio Code](https://code.visualstudio.com/)
   4. Etc.

Fork `Canada-ca/blogue-canada-ca-blog` to `[contributor]/blogue-canada-ca-blog`

Clone `[contributor]/blogue-canada-ca-blog` on your local computer

Go to netlify.com

Set up a Netlify account by logging in with your GitHub account (or you can sign up with an email and password)

Create two sites in Netlify for staging purposes. 

1. Choose GitHub as a Git provider 
2. Authorized Netlify on your `[contributor]` profile
3. Pick the `blogue-canada-ca-blog` repository
4. If no repositoriies are found, click the Configure Netlify on GitHub button
5. Install Netlify only on select repositories (`blogue-canada-ca-blog`)
6. Confirm the GitHub access
7. Choose the `release` as the branch to deploy
8. Add `-I` in the build command
9. For the publish directory, set it as `_site/[lang]` (`en` for English or `fr` for French)
10. Deploy your staging sites
11. In `Site settings > General > Site name`, give it a meaningful name like `[contributor]-staging-blog`