### The configuration can be confusing, here is some help.

* **g_debug=**           Leave this alone, it should be false, You don't need to turn this on.
* **g_bot_name=** Your bot name
* **g_bot_chan=** The channel your bot is going to participate in
* **g_bot_oauth=** your bots oauth code, so the bot can work.
* **g_bot_reqMembership=** Leave this alone, it should be true
* **g_bot_reqCommands=** Leave this alone, it should be true.
* **g_bot_reqTags=** Leave this alone, it should be false
* **g_smm_submit_max_in_list=** Maximum levels each user is allowed to have in the list.
* **g_smm_submits_open=** If you want the bot to have submissions enabled by default
* **g_smm_remove_after_nextrandom=** The checkbox in the gui, Removes the level from the list.
* **g_smm_submit_delay=** In minutes, how often a user may submit a level.
* **g_smm_message_all=** Set this to false, if you want to bot to respond the user in a whisper.
* **g_smm_max_queue=** Maximum allowed levels in a queue at a time.
* **g_smm_record_previous_levels_played=** creates the previous_level files if true.
* **g_smm_allow_previously_done_levels=** allows previously done levels if true
* **g_smm_record_levels_played=** creates the normal current_level files if true.
* **g_smm_follow_required=** Requires the user to be following the channel to submit a level
* **g_smm_play_beep_sound_on_first_level=** Plays a beep the first time a user submits a level after starting the bot
* **g_smm_require_good_looking_code=** Validates code through nintendo's bookmark site.
* **g_smm_allow_duplicate_submissions=** allows duplicate levels in the queue
* **g_smm_allow_command_delete=** allows the public use command, !delete. (allows users to remove their own levels)
* **g_smm_url_list=** URL to your google sheet public access
* **g_smm_url_list_streamer=** URL of a list of yours, maybe https://supermariomakerbookmark.nintendo.net/profile/my_name
* **g_smm_url_list_completed=** URL to your completed google sheet public access  

The following is for use with google sheets.
* g_forms_use=
* g_forms_url=
* g_forms_submit_entry=
* g_forms_level_entry=
* g_forms_use_completed=false
* g_forms_completed_url=
* g_forms_completed_submit_entry=
* g_forms_completed_level_entry=
* g_forms_completed_time_entry=
* g_forms_completed_deaths_entry=