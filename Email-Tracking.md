The Purpose Platform tracks email activity (sent, opened, clicked) in parallel with tracking provided by Sendgrid. The Platform also tracks actions taken after a user has clicked on a link to an action page in an email.

### Sends
When a blast email is sent, the Platform sends requests to Sendgrid to send emails in batches. A sent event for each email/user pair is recorded when the request is sent to Sendgrid. Sendgrid then sends the emails to users; sending may be throttled at Sendgrid.

### Opens
A 1px x 1px gif is embedded in each HTML email sent by the Platform. When a user opens the email, if they allow images to be loaded, a request for the image will be sent to the movement site. The movement site serves the image and notifies the Platform of the open via [API](https://github.com/PurposeOpen/Platform/blob/develop/app/controllers/api/email_tracking_controller.rb). The [Porpoise gem](https://github.com/PurposeOpen/Porpoise/blob/master/app/controllers/porpoise/beacon_controller.rb) provides this functionality on the movement site.