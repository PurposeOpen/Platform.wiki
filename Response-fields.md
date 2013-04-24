### Language ###

| Field | Description |
|-------|-------------|
| **iso_code** | Language's ISO code. i.e.: "en', "es" |
| **name** | Language's name in English. i.e.: "English", "Spanish" |
| **native_name** | Language's name in native language. i.e.: "English", "Español" |
| **is_default** | Boolean value indicating if language is default for movement |

### Featured Content ###

| Field | Description |
|-------|-------------|
| **id** | Featured content's internal ID |
| **featured_content_collection_id** | Featured content collection's internal ID |
| **button_text** | Button text |
| **created_at** | Featured content creation date |
| **updated_at** | Featured content last update date |
| **description** | Featured content description text.<br>_Note:_ Might contain unescaped HTML |
| **image** | Featured content associated image as an `<img>` tag  |
| **language_id** | Featured content associated language's ID |
| **position** | Zero-based featured content disposition on the sequence |
| **title** | Featured content title text.<br>_Note:_ Might contain unescaped HTML |
| **url** | Absolute or relative URL associated with the featured content |
| **date** | `deprecated` |

### Social Accounts ###

| Field | Description |
|-------|-------------|
| **facebook** | Movement's Facebook page URL |
| **flickr** | Movement's Flickr page URL |
| **orkut** | Movement's Orkut page URL |
| **tumblr** | Movement's Tumblr page URL |
| **twitter** | Movement's Twitter page URL |
| **youtube** | Movement's YouTube page URL |

### Member Required Fields ###

| Field | Description |
|---------------|------------------------|
| **first_name** | Member's first name. See [Note](https://github.com/PurposeOpen/Platform/wiki/_preview#note-these-fields-can-have-any-of-the-following-values-or-not-be-present-at-all-if-hidden-on-action-page--required-optional-or-refresh) below for possible values |
| **last_name** | Member's last name. See [Note](https://github.com/PurposeOpen/Platform/wiki/_preview#note-these-fields-can-have-any-of-the-following-values-or-not-be-present-at-all-if-hidden-on-action-page--required-optional-or-refresh) below for possible values |
| **country** | Member's country. See [Note](https://github.com/PurposeOpen/Platform/wiki/_preview#note-these-fields-can-have-any-of-the-following-values-or-not-be-present-at-all-if-hidden-on-action-page--required-optional-or-refresh) below for possible values |
| **postcode** | Member's ZIP/Postcode _(Only if country requires it)_. See [Note](https://github.com/PurposeOpen/Platform/wiki/_preview#note-these-fields-can-have-any-of-the-following-values-or-not-be-present-at-all-if-hidden-on-action-page--required-optional-or-refresh) below for possible values |
| **email** | Member's email. See [Note](https://github.com/PurposeOpen/Platform/wiki/_preview#note-these-fields-can-have-any-of-the-following-values-or-not-be-present-at-all-if-hidden-on-action-page--required-optional-or-refresh) below for possible values |
| **mobile_number** | Member's mobile phone number. See [Note](https://github.com/PurposeOpen/Platform/wiki/_preview#note-these-fields-can-have-any-of-the-following-values-or-not-be-present-at-all-if-hidden-on-action-page--required-optional-or-refresh) below for possible values |
| **home_number** | Member's home phone number. See [Note](https://github.com/PurposeOpen/Platform/wiki/_preview#note-these-fields-can-have-any-of-the-following-values-or-not-be-present-at-all-if-hidden-on-action-page--required-optional-or-refresh) below for possible values |
| **suburb** | Member's city / suburb. See [Note](https://github.com/PurposeOpen/Platform/wiki/_preview#note-these-fields-can-have-any-of-the-following-values-or-not-be-present-at-all-if-hidden-on-action-page--required-optional-or-refresh) below for possible values |
| **street_address** | Member's street address. See [Note](https://github.com/PurposeOpen/Platform/wiki/_preview#note-these-fields-can-have-any-of-the-following-values-or-not-be-present-at-all-if-hidden-on-action-page--required-optional-or-refresh) below for possible values |

### Member ###

| Field | Description |
|-------|-------------|
| **id** | Member's internal ID |
| **email** | Member's email address |
| **first_name** | Member's first name |
| **last_name** | Member's last name |
| **is_admin** | Boolean value indicating if user is administrator |
| **is_member** | Boolean value indicating if user is a regular movement's member |
| **is_volunteer** | `deprecated` |
| **join_email_sent** | Boolean value indicating if Join email was already sent to member |
| **language_id** | Member's preferred language internal ID |
| **movement_id** | Movement to which the user belongs internal ID  |
| **name_safe** | Boolean indicating if member's name has been analyzed for profanities |
| **permanently_unsubscribed** | Boolean indicating if member has been permanently unsubscribed and should not receive new emails |
| **random** | Random number `internal use` |
| **source** | Source from where member was created (i.e.: movement site, data migration, etc) |
| **country_iso** | Member's country ISO code |
| **postcode** | Member's ZIP/Postcode |
| **state** | Member's state name |
| **street_address** | Member's street address |
| **suburb** | Member's suburb |
| **home_number** | Member's home phone number |
| **mobile_number** | Member's mobile phone number |
| **created_at** | Member's creation date |
| **created_by** | Admin user who created the user |
| **updated_at** | Member's last update date |
| **updated_by** | Admin user who last updated the user |
| **deleted_at** | Member's deletion date |


### Feed ###

| Field | Description |
|-------|-------------|
| **id** | Activity Id |
| **html** | Activity HTML content, its depends on User Activity Type: if Activity Type = 'Subscribed' then retrieves Ask Module HTML content, else if Activity Type ='ActionTaken' then retrieves Content Module HTML content, else if Activity Type = 'EmailClicked' then returns "#{member_name} Member clicked a link in the #{email.name} email.", else if Activity Type = 'EmailViewed' then returns "#{member_name} Member opened the #{email.name} email." , else if Activity Type = 'Unsubscribed' then returns "#{member_name} Member unsuscribed from #{email.name}!" |
| **timestamp** | Activity Creation Date|
| **timestamp_in_words** | Activity Creation Formatted Date |
| **first_name** | User first name |
| **last_name** | User last name |
| **country_iso** | User country iso |
| **country** | User country |

### Content Module ###

| Field | Description |
|-------|-------------|
| **alternate_key** | Content Module alternate Identifier  |
| **content** |  Content Module HTML content|
| **created_at** | Content Module Creation Date |
| **id** | Content Module Identifier  |
| **language_id** |  Content Module Language Identifier |
| **live_content_module_id** | Content Module Live Identifier |
| **options** | Content Module Options Hash, i.e: <br>**_{"button_text":"ACT NOW","petition_statement":"lorep ip sum...",<br>"signatures_goal":999987,"thermometer_threshold":100,"comments_enabled":"1",<br>"comment_label":"Comment:","comment_text":"This is the pre-populated comment text...","disabled_title":"foo",<br>"disabled_content":"bar","active":"true"}_**  |
| **public_activity_stream_template** | Template with place-holders to record the users activity events on current Module  |
| **title** | Content Module Title |
| **updated_at** | Content Module Updated Date |
| **type** | Content Module Type, possible values are <br>('HtmlModule','PetitionModule','TellAFriendModule','JoinModule','AccordionModule',<br>'UnsubscribeModule','DonationModule','EmailTargetsModule','TaxDeductibleDonationModule',

### Action Page ###

| Field | Description |
|-------|-------------|
| **action_sequence_id** | Action page sequence identifier  |
| **alternate_key** | Action page Alternate Identifier |
| **content_page_collection_id** | Related Collection id |
| **created_at** | Action page creation date |
| **created_by** | Action page User Name created by |
| **crowdring_campaign_name** |  Campaign Name related to current action page|
| **deleted_at** | Action page deletion date |
| **id** | Action page identifier |
| **live_page_id** | Action page live identifier |
| **movement_id** | Movement identifier related to current action page |
| **name** |  Action page Name|
| **paginate_main_content** | Flag to indicate if main action page content should be paginated or not |
| **position** | Action page position |
| **_required_user_details_** | See [Member Required Fields](https://github.com/PurposeOpen/Platform/wiki/Response-fields#member-required-fields)  |
| **slug** | Action Page slug |
| **updated_at** | Action page updated date |
| **updated_by** | User Name created by |
| **views** | Number of times viewed by users |

### Share Counts ###

| Field | Description |
|-------|-------------|
| **facebook**           | Facebook shares count             |
| **twitter**            | Twitter shares count              |
| **email**              | Email to a Friend shares count    |