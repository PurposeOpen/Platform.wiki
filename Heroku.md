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


### Create Your Movement App

### What Will it Cost?