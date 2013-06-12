### Multitenancy

If you have more than one movement, to improve the performance of queries that use the following tables, and to reduce the impact of a movements' data on other movements, partition the tables by movement:

- push_sent_emails
- push_viewed_emails
- push_clicked_emails
- push_spammed_emails 