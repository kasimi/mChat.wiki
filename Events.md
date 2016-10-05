## PHP Events (Hook Locations)

| Identifier | Placement | Arguments | Added in Release | Explanation |
| --- | --- | --- | --- | --- |
| dmzx.mchat.<br>acp_globalsettings_modify_template_data | controller/<br>acp_controller.php | error, template_data | 2.0.0-RC7 | Event to modify ACP global settings template data |
| dmzx.mchat.<br>acp_globalsettings_update_data | controller/<br>acp_controller.php | error, mchat_new_config | 2.0.0-RC7 | Event to modify ACP global settings data before they are updated |
| dmzx.mchat.<br>acp_globalusersettings_modify_template_data | controller/<br>acp_controller.php | error, template_data | 2.0.0-RC7 | Event to modify ACP global user settings template data |
| dmzx.mchat.<br>acp_globalusersettings_update_data | controller/<br>acp_controller.php | error, mchat_new_config, mchat_new_user_config | 2.0.0-RC7 | Event to modify ACP global user settings data before they are updated |
| dmzx.mchat.<br>action_add_after | core/<br>mchat.php | is_new_session, message, message_data, response, return_raw | 2.0.0-RC6 | Event to modify message data of a user's new message before it is sent back to the user |
| dmzx.mchat.<br>action_add_before | core/<br>mchat.php | message, message_data | 2.0.0-RC6 | Event to modify a new message before it is inserted in the database |
| dmzx.mchat.<br>action_before | core/<br>functions.php | action, message_id, sql_ary, update_session_infos | 2.0.0-RC6 | Event to modify the SQL query that adds, edits or deletes an mChat message |
| dmzx.mchat.<br>action_delete_after | core/<br>mchat.php | author, message_id, response, return_raw | 2.0.0-RC6 | Event that is triggered after an mChat message was deleted |
| dmzx.mchat.<br>action_edit_after | core/<br>mchat.php | author, message, message_id, response, return_raw | 2.0.0-RC6 | Event to modify the data of an edited message |
| dmzx.mchat.<br>action_refresh_after | core/<br>mchat.php | response, return_raw, rows | 2.0.0-RC6 | Event to modify the data that is sent to the user after checking for new mChat message |
| dmzx.mchat.<br>action_refresh_before | core/<br>mchat.php | keep_session_alive, need_log_update | 2.0.0-RC6 | Event that is triggered before new mChat messages are checked |
| dmzx.mchat.<br>action_refresh_get_messages_before | core/<br>mchat.php | last_id, log_edit_del_ids, offset, response, total | 2.0.0-RC6 | Event that allows modifying data before new mChat messages are fetched |
| dmzx.mchat.<br>action_refresh_process_log_row | core/<br>mchat.php | log_row, response | 2.0.0-RC6 | Event that allows processing log messages |
| dmzx.mchat.<br>action_whois_after | core/<br>mchat.php | response, return_raw | 2.0.0-RC6 | Event to modify the result of the Who Is Online update |
| dmzx.mchat.<br>active_users_after | core/<br>functions.php | active_users, mchat_users | 2.0.0-RC6 | Event to modify collected data about active mChat users |
| dmzx.mchat.<br>active_users_sql_before | core/<br>functions.php | sql_array | 2.0.0-RC6 | Event to modify the SQL query that fetches active mChat users |
| dmzx.mchat.<br>get_messages_modify_sql | core/<br>functions.php | last_id, message_ids, offset, sql_array, total | 2.0.0-RC6 | Event to modify the SQL query that fetches mChat messages |
| dmzx.mchat.<br>global_modify_template_data | core/<br>mchat.php | template_data | 2.0.0-RC6 | Event that allows adding global templte data for mChat |
| dmzx.mchat.<br>global_settings_modify | core/<br>settings.php | global_settings | 2.0.0-RC7 | Event to modify global settings data |
| dmzx.mchat.<br>insert_posting_before | core/<br>functions.php | forum_id, is_hidden_login, is_mode_enabled, mode, post_id, sql_array | 2.0.0-RC6 | Event that allows to modify data of a posting notification before it is inserted in the database |
| dmzx.mchat.<br>message_modify_template_data | core/<br>mchat.php | datetime, is_notification, is_poster, message_age, message_for_edit, minutes_ago, row, template_data, username_full | 2.0.0-RC6 | Event to modify the template data of an mChat message before it is sent to the template |
| dmzx.mchat.<br>prune_before | core/<br>functions.php | prune_ids | 2.0.0-RC6 | Event to modify messages that are about to be pruned |
| dmzx.mchat.<br>render_page_after | core/<br>mchat.php | actions, page | 2.0.0-RC6 | Event that is triggered after mChat was rendered |
| dmzx.mchat.<br>render_page_before | core/<br>mchat.php | page | 2.0.0-RC6 | Event that is triggered before mChat is rendered |
| dmzx.mchat.<br>render_page_pagination_before | core/<br>mchat.php | archive_url, limit, start, total_messages | 2.0.0-RC6 | Event to modify mChat pagination on the archive page |
| dmzx.mchat.<br>total_message_count_modify_sql | core/<br>functions.php | sql_array | 2.0.0-RC6 | Event to modifying the SQL query that fetches the total number of mChat messages |
| dmzx.mchat.<br>ucp_modify_template_data | controller/<br>ucp_controller.php | auth_count, error, template_data | 2.0.0-RC7 | Event to modify UCP settings template data |
| dmzx.mchat.<br>ucp_settings_modify | core/<br>settings.php | ucp_settings | 2.0.0-RC7 | Event to modify UCP settings data |
| dmzx.mchat.<br>ucp_update_data | controller/<br>ucp_controller.php | error, mchat_new_config | 2.0.0-RC7 | Event to modify UCP settings data before they are updated |
