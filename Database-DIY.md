This article is a bit about how the fireball.db database used in Allo works, and how you can insert data to mimic conversations when using AlloAllo. If you would rather just restore a titanium backup and do none of this, you can find the link on the main page in the readme.

## fireball.db
The database is found in /data/data/com.google.android.apps.fireball/databases/fireball.db. It's recommended you edit **on device**, because it needs to have the app's owner, or it will crash. So, to prevent having to mess with chown, I recommend using Root Explorer + SQLite Editor on the device.

## Tables
There's lots of tables in the database, but the three we are interested in are:
- conversation_participants: Links users and conversations together
- conversations: List of conversations
- fireball_users: List of users

The best place to start is fireball_users, as we can declare users there and get started

### fireball_users
This table contains a list of users, which can be used in conversations. Contact images and names are declared here.

| Column Name | Use | Example |
| --- |:-:| :-:|
| user_id | The user's ID (unique) | 1 |
| id_type | If a bot or not (makes no difference right now) | 1 (user) |
| display_id | Their name | John Smith |
| registration_state | If verified (makes no difference right now) | 1 |
| notification_enabled | Show notifications | 1 |
| notification_sound_uri | URI of the notification sound | 1 |
| is_blocked | Whether the user is blocked | 0 | 
| is_self | If the user is "you" | 1 for a single user, 0 for the rest |
| contact_user_photo | Their contact photo (makes no difference right now) | 1 |
| contact_id | Their contact ID (makes no difference right now) | 1 |
| contact_lookup_key | Their lookup key  (makes no difference right now) | 1 |
| contact_display_name | Their name | John Smith |
| contact_avatar_uri | The URI of their avatar (makes no difference right now) | 1 |
| contact_phone_type | Unknown, may be to do with country code | 1 |
| contact_phone_type_custom | Unknown | 1 | 
| profile_display_name | Their name | John Smith |
| profile_thumbnail_uri | The image used in their profile picture | http://i.imgur.com/z5pA0Mn.png |
| thumbnail_content_type | Presumably the image type (makes no difference right now) | Leave empty |
| profile_avatar_uri | The image used in their profile picture | http://i.imgur.com/z5pA0Mn.png |
| profile_remote_content_handle | Unknown | Leave empty |
| profile_avatar_content_type | Presumably the image type (makes no difference right now) | Leave empty |
| last_update_time | Presumably the last time they updated their profile, for caching maybe? | 0 |

### conversations
This table is responsible for the conversations in the list

| Column Name | Use | Example |
| --- |:-:| :-:|
| default_name | The name of the chat | Hello World! |
| conversation_type | 1 to 1 or group | 1 for 1 to 1, 2 for group |
| group_conversation_id | id of chat (unique) | 1 |
| group_conversation_name | The name of the chat | Hello World! |
| group_avatar_uri | URI for the chat image | http://i.imgur.com/B6jo8A7.png |
| group_avatar_remote_content_handle | Unknown | Leave empty |
| group_thumbnail_uri | URI for the chat image | http://i.imgur.com/B6jo8A7.png |
| created_on_server | Presumably whether the servers have made the chat yet (makes no difference right now) | 1 |
| latest_message_id | The ID of the latest message | 1 (it's a long ID usually) |
| snippet_text | The subtitle text shown on the list | This is Allo! |
| preview_content_type | Presumably for images in the list, à la hangouts (makes no difference right now) | 1 |
| status | Does something to do with read ticks | 1 |
| sort_timestamp | The UNIX time of the last message received, we can just leave it as 1 | 1 |
| last_read_timestamp | The timestamp of the last time a message was read, presumably to show "Last read" | 1 |
| participant_contact_id | The contact ID of the participant (presumably for 1 to 1) | 1 |
| participant_lookup_key | The contact lookup key for the participant (presumably for 1 to 1 | 1 |
| participant_normalised_destination | Unknown | 1 |
| current_self_id | The ID of you, from fireball_users | 1 (or whatever ID you set is_self to 1 with) |
| participant_count | The number of people in the chat | 2 | 
| notification_enabled | Whether to show notifications for the chat | 1 | 
| notification_sound_uri | The URI of the notification sound | 1 |
| notification_vibrate | Whether to vibrate too | 1 |
| conversation_style | The style of the conversation (makes no difference right now) | 1 | 
| backchannel_default_timeout_ms | Unknown | 1 |
| taychon_id_type | Presumably something to do with bots | 1 |
| taychon_id_destination | Bots again probably | 1 |
| conversation_theme_id | The theme of the conversation | 1 is normal, 2 is incognito | 

### conversation_participants 
This table links conversations with users

| Column Name | Use | Example |
| --- |:-:| :-:|
| conversation_id | The ID of the conversation, declared in the conversations table (unique) | 1 |
| participant_id | The ID of the participant, declared in the fireball_users table | 1 |
| conversation_style | The style of the conversation (makes no difference right now) | 1 | 

Note that for a group chat to show you as not being left, you **must** add the is_self 1 user to this table with the correct conversation ID

### messages
This table I initially couldn't get to work properly, but after adding and removing a "user" from a group, a message appeared that I could use as an example

| Column Name | Use | Example |
| --- |:-:| :-:|
| message_id | A unique message ID value, unknown if it has some sort of requirement | 1 |
| conversation_id | The ID of the conversation it's linked to, declared in the conversations table | 1 |
| sender_id | The ID of the user who send the message | 1 |
| sent_timestamp | When the message was sent in UNIX time | 1 |
| received_timestamp | When the message was received, in UNIX time | 1 |
| server_timestamp | Presumably the timestamp held by the server of the message, in UNIX time | 1 |
| txn_timestamp_usec | Unknown | 0 |
| message_status | Something to do with the read status. (Appears to make no difference right now) | 1 |
| aggregate_delivery_status | Whether the message has been delivered | 0 is not sent, 1 is sent | 
| seen | Whether the message has been seen (I think) | 1 (set it to 0 to show a little number on the conversation list) |
| read_status | Whether the message has been read | 1 | 
| text | The message content (optional) | Hello World! (or empty) | 
| text_size | The size of the text, appears to be 0 - 10 | 5 |
| content_size | The size of the content, unknown how that works | 0 |
| media_class | Unknown | Leave empty |
| thumbnail_data | The URL for the thumbnail if it's an image (optional) | http://i.imgur.com/lnEaWqp.gif or empty |
| blob_data | Something to do with voice messages most likely | Leave empty | 
| youtube_url | The URL of a YouTube link (optional) | https://www.youtube.com/watch?v=7SiimxmB-Uw or empty | 
| youtube_thumbnail | The URL of a YouTube thumbnail image (optional) | https://i.ytimg.com/vi/7SiimxmB-Uw/hqdefault.jpg or empty |
| uri | The image link if it's an image (optional) | http://i.imgur.com/lnEaWqp.gif or empty |
| content_handle | Unknown | Leave empty |
| content_type | If it's an image, the type of image (optional) | image/gif |
| width | Width (Appears to make no difference right now) | 0 |
| height | Height (Appears to make no difference right now) | 0 |
| duration_ms | Probably the length of a voice message | 0 | 
| initial_insert_timestamp | The the message was sent? (UNIX) | 1 | 
| type | The message type (see below) | 1 |
| profile_change | Unknown, maybe it tells the group if you change your profile? | Leave empty |
| sticker_set_id | The ID of the sticker set (I couldn't get this to work) | 0 |
| sticker_id | The ID of the sticker (I couldn't get this to work) | 0 |
| location_lat | The message's location's latitude | 0 |
| location_lng | The messages's location's longitude | 0 | 
| location_id | Unknown, maybe the name of the location? | Leave empty | 
| expairation_time_ms | How long until the message expires in ms | Leave empty, untested | 
| bot_destination_id | Unknown, something to do with bots | Leave empty |
| bot_origin_id | Unknown, something to do with bots | Leave empty |
| bot_context | Unknown, something to do with bots | Leave empty |

**Message Types**
- **1:** Normal
- **2:** Unknown (maybe bot)
- **3:** %1s was added by you
- **4:** %1s was removed by you