## PHP Events (Hook Locations)

| Identifier | Placement | Arguments | Added in Release | Explanation |
| --- | --- | --- | --- | --- |
| dmzx.mchat.acp_globalsettings_modify_template_data | controller/acp_controller.php | error, template_data | 2.0.0-RC7 | Event to modify ACP global settings template data |
| dmzx.mchat.acp_globalsettings_update_data | controller/acp_controller.php | error, mchat_new_config | 2.0.0-RC7 | Event to modify ACP global settings data before they are updated |
| dmzx.mchat.acp_globalusersettings_modify_template_data | controller/acp_controller.php | error, template_data | 2.0.0-RC7 | Event to modify ACP global user settings template data |
| dmzx.mchat.acp_globalusersettings_update_data | controller/acp_controller.php | error, mchat_new_config, mchat_new_user_config | 2.0.0-RC7 | Event to modify ACP global user settings data before they are updated |
| dmzx.mchat.action_add_after | core/mchat.php | is_new_session, message, message_data, response, return_raw | 2.0.0-RC6 | Event to modify message data of a user's new message before it is sent back to the user |
| dmzx.mchat.action_add_before | core/mchat.php | message, message_data | 2.0.0-RC6 | Event to modify a new message before it is inserted in the database |
| dmzx.mchat.action_before | core/functions.php | action, message_id, sql_ary, update_session_infos | 2.0.0-RC6 | Event to modify the SQL query that adds, edits or deletes an mChat message |
| dmzx.mchat.action_delete_after | core/mchat.php | author, message_id, response, return_raw | 2.0.0-RC6 | Event that is triggered after an mChat message was deleted |
| dmzx.mchat.action_edit_after | core/mchat.php | author, message, message_id, response, return_raw | 2.0.0-RC6 | Event to modify the data of an edited message |
| dmzx.mchat.action_refresh_after | core/mchat.php | response, return_raw, rows | 2.0.0-RC6 | Event to modify the data that is sent to the user after checking for new mChat message |
| dmzx.mchat.action_refresh_before | core/mchat.php | keep_session_alive, need_log_update | 2.0.0-RC6 | Event that is triggered before new mChat messages are checked |
| dmzx.mchat.action_refresh_get_messages_before | core/mchat.php | last_id, log_edit_del_ids, offset, response, total | 2.0.0-RC6 | Event that allows modifying data before new mChat messages are fetched |
| dmzx.mchat.action_refresh_process_log_row | core/mchat.php | log_row, response | 2.0.0-RC6 | Event that allows processing log messages |
| dmzx.mchat.action_whois_after | core/mchat.php | response, return_raw | 2.0.0-RC6 | Event to modify the result of the Who Is Online update |
| dmzx.mchat.active_users_after | core/functions.php | active_users, mchat_users | 2.0.0-RC6 | Event to modify collected data about active mChat users |
| dmzx.mchat.active_users_sql_before | core/functions.php | sql_array | 2.0.0-RC6 | Event to modify the SQL query that fetches active mChat users |
| dmzx.mchat.get_messages_modify_sql | core/functions.php | last_id, message_ids, offset, sql_array, total | 2.0.0-RC6 | Event to modify the SQL query that fetches mChat messages |
| dmzx.mchat.global_modify_template_data | core/mchat.php | template_data | 2.0.0-RC6 | Event that allows adding global templte data for mChat |
| dmzx.mchat.global_settings_modify | core/settings.php | global_settings | 2.0.0-RC7 | Event to modify global settings data |
| dmzx.mchat.insert_posting_before | core/functions.php | forum_id, is_hidden_login, is_mode_enabled, mode, post_id, sql_array | 2.0.0-RC6 | Event that allows to modify data of a posting notification before it is inserted in the database |
| dmzx.mchat.message_modify_template_data | core/mchat.php | datetime, is_notification, is_poster, message_age, message_for_edit, minutes_ago, row, template_data, username_full | 2.0.0-RC6 | Event to modify the template data of an mChat message before it is sent to the template |
| dmzx.mchat.prune_before | core/functions.php | prune_ids | 2.0.0-RC6 | Event to modify messages that are about to be pruned |
| dmzx.mchat.render_page_after | core/mchat.php | actions, page | 2.0.0-RC6 | Event that is triggered after mChat was rendered |
| dmzx.mchat.render_page_before | core/mchat.php | page | 2.0.0-RC6 | Event that is triggered before mChat is rendered |
| dmzx.mchat.render_page_pagination_before | core/mchat.php | archive_url, limit, start, total_messages | 2.0.0-RC6 | Event to modify mChat pagination on the archive page |
| dmzx.mchat.total_message_count_modify_sql | core/functions.php | sql_array | 2.0.0-RC6 | Event to modifying the SQL query that fetches the total number of mChat messages |
| dmzx.mchat.ucp_modify_template_data | controller/ucp_controller.php | auth_count, error, template_data | 2.0.0-RC7 | Event to modify UCP settings template data |
| dmzx.mchat.ucp_settings_modify | core/settings.php | ucp_settings | 2.0.0-RC7 | Event to modify UCP settings data |
| dmzx.mchat.ucp_update_data | controller/ucp_controller.php | error, mchat_new_config | 2.0.0-RC7 | Event to modify UCP settings data before they are updated |
