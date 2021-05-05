# Content publishing workflow

- DTO Content calendar
- Draft blog post
- Send to others for review
- Create Tweets and LinkedIn posts and send for approval
- Send to manager, director for approval
- Send to translation
- Send posts to MinDG for information
- Send approved tweets to TBS Social Media Calendar and @DigitalCDN Calendar
- French QA
- Final QA
- Publish
- Put link in desgin system menu

## Set Up Version Control With Github

Rule of content workflow number 4: We need to be orderly hoarders. To do that, we use Github. And while it looks scary, it isn’t that hard to learn.

1. Install Git on your computer. You can get the [Windows installer here](https://git-scm.com/download/win) and the [OS X installer here](https://git-scm.com/download/mac). If you’re on Linux, I’ll assume you know what you’re doing.
2. Go to github.com
3. Set up an account
4. Download a Git desktop client
   1. [GitHub desktop client](https://desktop.github.com/)
   2. [GitKraken](https://www.gitkraken.com/)
   3. [Visual Studio Code](https://code.visualstudio.com/)
   4. Etc.

Fork `Canada-ca/blogue-canada-ca-blog` to `[YOUR USERNAME]/blogue-canada-ca-blog`

Clone [YOUR USERNAME]/blogue-canada-ca-blog on your local computer

Go to netlify.com

Set up a Netlify account by logging in with your GitHub account (or you can sign up with an email and password)

Create two sites in Netlify for staging purposes. 

1. Choose GitHub as a Git provider 
2. Authorized Netlify on your `[YOUR USERNAME]` profile
3. Pick the `blogue-canada-ca-blog` repository
4. If no repositoriies are found, click the Configure Netlify on GitHub button
5. Install Netlify only on select repositories (`blogue-canada-ca-blog`)
6. Confirm the GitHub access
7. Choose the `release` as the branch to deploy
8. Add ` -I` in the build command
9. For the publish directory, set it as `_site/[lang]` (`en` for English or `fr` for French)
10. Deploy your staging sites
11. In Site settings > General > Site name, give it a meaningful name like `[YOUR USENAME]-staging-blog`

## Getting started

### Gitflow workflow

The Gitflow workflow defines a strict branching model designed around the blog release. This provides a robust framework for managing large projects. Gitflow is ideally suited for projects that have a scheduled release cycle. This workflow doesn’t add any new concepts or commands beyond what’s required for the Feature Branch Workflow.

Decide on branch strategies fork Canada-ca/blogue-canada-ca-blog

* Draft branch (develop)
* Ready for review branch (feature)
* Live branch (release)
* Debugging branch (hotfix)

Create a Pull Request

### Other tools

Install Typora