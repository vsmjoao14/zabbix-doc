[comment]: # ({6378a505-52e806d3})
# 16 What's new in Zabbix 7.0.11

[comment]: # ({/6378a505-52e806d3})

[comment]: # ({e34b4ee6-f08ccac3})
#### Asynchronous DNS resolution

The agent poller and SNMP poller can now be configured to use the *c-ares* library (version 1.16.0 or newer) instead of the *libevent* DNS resolver. This allows for potentially faster and more flexible DNS resolution.

To enable c-ares, Zabbix must be [configured](/manual/installation/install#configure-the-sources) with the `--with-ares` option.

Note that starting from c-ares 1.31.0, DNS caching is enabled by default.

[comment]: # ({/e34b4ee6-f08ccac3})

[comment]: # ({24d0dfdb-74778a24})
#### Webhook integrations updated

The following out-of-the-box webhooks now support all event types and have been improved for code efficiency, maintainability, and functionality, with changes reflected in the documentation:

-   [Discord](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/discord/README.md?at=refs%2Fheads%2Frelease%2F7.0) - script updated to use Discord API v10; hardcoded custom message format for trigger-based events removed.
-   [GitHub](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/github/README.md?at=refs%2Fheads%2Frelease%2F7.0) - GitHub API version parameter introduced to use a static version instead of the latest; in cases of escalation, existing issues are now updated instead of new ones being created; issue labels and adjustable prefixes in webhook parameters added.
-   [GLPI](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/glpi/README.md?at=refs%2Fheads%2Frelease%2F7.0) - message templates updated.
-   [Jira](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/jira/README.md?at=refs%2Fheads%2Frelease%2F7.0) - trigger and service actions now support mapping of Zabbix event severities to Jira ticket priorities (via parameters `severity_information`, `severity_high`, etc.); support for custom Jira priorities added to all autoregistration, discovery, and internal actions (via parameters `jira_priority_discovery`, `jira_priority_autoregistration`, `jira_priority_internal`); Jira custom fields for ticket creation added to all actions (previously only trigger); problem event messages are now sent to the Jira ticket description, and default OK event messages are now added as comments.
-   [Jira Service Management](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/jira_service_management/README.md?at=refs%2Fheads%2Frelease%2F7.0) (previously Jira Service Desk) - trigger and service actions now support mapping of Zabbix event severities to Jira ticket priorities; support for custom Jira priorities added to all autoregistration, discovery, and internal actions; Jira custom fields for ticket creation added to all actions (previously only trigger); support added for date and time, radio button, checkbox, single and multiple choice custom fields; URL custom field behavior adjusted; support for ticket labels added and issue name format updated to match the [Jira](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/jira/README.md?at=refs%2Fheads%2Frelease%2F7.0) media type; both private (default) and public comment options now available for escalations; in cases where event severity is updated between escalations, task priority no longer reverts to the original.
-   [MS Teams](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/msteams/README.md?at=refs%2Fheads%2Frelease%2F7.0) - message templates updated.
-   [OTRS CE](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/otrs_ce/README.md?at=refs%2Fheads%2Frelease%2F7.0) - support added for closing incidents of resolved problems.
-   [PagerDuty](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/pagerduty/README.md?at=refs%2Fheads%2Frelease%2F7.0) - support added for closing incidents of resolved problems; API token moved to user media settings via `{ALERT.SENDTO}`.
-   [Slack](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/slack/README.md?at=refs%2Fheads%2Frelease%2F7.0) - deprecated parameter `slack_as_user` removed; templates implemented for messages sent to Slack.
-   [Telegram](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/telegram/README.md?at=refs%2Fheads%2Frelease%2F7.0) - support for reply messages added.
-   [Zammad](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/zammad/README.md?at=refs%2Fheads%2Frelease%2F7.0) - previously hardcoded user group “Users” moved to a webhook parameter; event tags no longer created by default.

[comment]: # ({/24d0dfdb-74778a24})

[comment]: # ({e2e4cc7c-daa5beb4})
#### SMART plugin for Zabbix agent 2 updated

The `smart.disk.get` item key in the [SMART Zabbix agent 2 plugin](/manual/appendix/config/zabbix_agent2_plugins/smart_plugin) now returns both raw and normalized values for SMART attributes.

[comment]: # ({/e2e4cc7c-daa5beb4})

[comment]: # ({4dd2e111-b11ef9aa})

#### Performance improvements

Trend update performance on TimescaleDB has been increased by using upserts instead of updates.

Zabbix server performance has been enhanced by implementing parallel syncing of trends and avoiding range queries, resulting in faster shutdown times on MySQL, PostgreSQL and TimescaleDB.

[comment]: # ({/4dd2e111-b11ef9aa})

[comment]: # ({61643bb4-56aab526})
#### Templates

For changes to existing templates and information on new templates, see [Template changes](/manual/installation/template_changes#changes-in-7.0.11).

[comment]: # ({/61643bb4-56aab526})

[comment]: # ({2300ef51-38b36528})
#### Improved layout for “Custom on fail” option in item preprocessing

The [item value preprocessing](/manual/config/items/preprocessing) tab's "Custom on fail" options are now displayed correctly in all supported language localizations. Previously, misalignment in some translations led to configuration ambiguity when setting custom error‐handling actions for preprocessing steps. With this fix the control is rendered consistently, and after selecting the "Custom on fail" checkbox the available options are now presented as a dropdown list instead of radio buttons — providing a clearer and more compact interface.

[comment]: # ({/2300ef51-38b36528})
