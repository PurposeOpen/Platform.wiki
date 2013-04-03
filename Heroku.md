### Set Up
- Create a [Heroku](heroku.com) account.
- Either install the Heroku [toolbelt](https://toolbelt.heroku.com/), or install the 'heroku' gem on your dev machine.

### Create Your Purpose Platform App
- Create the app on the [cedar stack](https://devcenter.heroku.com/articles/cedar):  
`heroku create app_name --stack cedar`

### [Addons](https://addons.heroku.com/)
- MySQL database (for example ClearDB)
- Sengrid
- Solr (Websolr)

Suggested Addons
- Memcache
- Heroku Scheduler for running `rake cron:update_email_stats`

### Deploy your Purpose Platform App
Creating a Heroku app from the repo's directory [creates a remote](https://devcenter.heroku.com/articles/git) named 'heroku'. Some people rename their remotes to reflect their apps ('production', 'staging' etc.). The configs can be changed by editing .git/config.
- deploy:  
`git push heroku master`

### Create Your Movement App

### What Will it Cost?