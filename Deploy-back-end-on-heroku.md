# Deploy using Heroku Git

Use git in the command line or a GUI tool to deploy this app.

## Install the Heroku CLI on your device

Download and install the [Heroku CLI](https://devcenter.heroku.com/articles/heroku-command-line)
If you haven't already, log in to your Heroku account and follow the prompts to create a new SSH public key.

`heroku login`

* Connecting to heroku with Vince's account is needed to push on genuine repo

From memoria root folder, run these git commands :

```bash
# Add remote heroku to your local repo
git remote add heroku https://git.heroku.com/memoriapo.git
# Move HEAD on main branch (conventionnal branch to push to heroku)
git switch main
# Push only folder './back' on main branch to remote heroku
git subtree push -P back heroku main
```

# Reset a Git Repository

⚠️⚡ *Resetting the Git repository deletes all source code and Git history, so make sure you have another copy of the repository first.* ⚡⚠️ 

To reset or purge an app’s Heroku Git repository, use the heroku-repo CLI plugin:
```bash
heroku plugins:install heroku-repo
heroku repo:reset --app appname
```