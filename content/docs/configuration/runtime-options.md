---
title: Runtime options
description: Mailpit runtime flags & environment variables
weight: 1
section: configuration
keywords: [flags, options]
---

Mailpit's runtime options are listed below. Please note that these are always current with the latest release and may differ from older releases.

## General

{{< option flag="database" env="MP_DATABASE" >}}
Specify the local database filename to store persistent data. The default is a local temporary file which is auto-deleted when Mailpit exits.
You can optionally use a remote rqlite database by specifying a "http address" ([see docs](../email-storage/)).
{{< /option >}}

{{< option flag="disable-wal" env="MP_DISABLE_WAL" added="v1.23.0" default="false" >}}
Disable [Write-Ahead Logging](https://sqlite.org/wal.html) (WAL) support for local database.
WAL (enabled by default) provides better performance, however is not compatible with network file systems such as NFS or Samba.
Set this option if you intend to use persistent storage on a network volume.
{{< /option >}}

{{< option flag="disable-version-check" env="MP_DISABLE_VERSION_CHECK" added="v1.26.2" default="false" >}}
Disable Mailpit's automatic version checking. When enabled, Mailpit will not contact GitHub to check for new releases.
{{< /option >}}

{{< option flag="disable-auto-vacuum" env="MP_DISABLE_AUTO_VACUUM" added="v1.29.5" default="false" >}}
Disable automatic VACUUMing of the local SQLite database. This is not recommended as it may lead to increased database file size and reduced performance over time
([see docs](../email-storage/#automated-message-pruning)).
{{< /option >}}

{{< option flag="compression" env="MP_COMPRESSION" added="v1.23.0" default="1" >}}
Compression level to store raw messages in the database (0-3) ([see docs](../compression/).)
{{< /option >}}

{{< option flag="label" env="MP_LABEL" >}}
Set an optional label to identify this Mailpit instance. This adds the label to the web UI, SMTP and POP3 servers.
{{< /option >}}

{{< option flag="tenant-id" env="MP_TENANT_ID" >}}
Set a tenant ID (table prefix). This is used to isolate the data from other Mailpit instances sharing the same data file ([see docs](../email-storage/)).
{{< /option >}}

{{< option flag="max" env="MP_MAX_MESSAGES" default="500" >}}
Maximum number of messages to store. Mailpit will periodically delete the oldest messages if greater than this.
Set to `0` to disable auto-deletion ([see docs](../email-storage/#automated-message-pruning)).
{{< /option >}}

{{< option flag="max-age" env="MP_MAX_AGE" >}}
Maximum age of messages to store in either (h)ours or (d)ays. Mailpit will periodically delete the oldest messages if greater than this.
The value must be either in hours (eg: `--max-age 36h`) or days (eg: `--max-age 14d`) ([see docs](../email-storage/#automated-message-pruning)).
{{< /option >}}

{{< option flag="max-message-size" env="MP_MAX_MESSAGE_SIZE" added="v1.30.0" default="50" >}}
Maximum size in MB of messages to accept via SMTP & API. Messages larger than this will be rejected.
{{< /option >}}

{{< option flag="use-message-dates" env="MP_USE_MESSAGE_DATES" default="false" >}}
Use message header date as the Mailpit received date & time instead of the SMTP-received date & time.
{{< /option >}}

{{< option flag="ignore-duplicate-ids" env="MP_IGNORE_DUPLICATE_IDS" default="false" >}}
Ignore duplicate messages based on Message-Ids.
{{< /option >}}

{{< option flag="log-file" env="MP_LOG_FILE" >}}
Log Mailpit output to file instead of stdout. eg: `--log-file /path/to/logfile.log`
{{< /option >}}

{{< option flag="quiet" env="MP_QUIET" default="false" >}}
Quiet logging (errors only)
{{< /option >}}

{{< option flag="verbose" env="MP_VERBOSE" default="false" >}}
Verbose logging (debug)
{{< /option >}}

## Web UI & API

{{< option flag="listen" env="MP_UI_BIND_ADDR" default="0.0.0.0:8025" >}}
HTTP bind interface and port for UI.
{{< /option >}}

{{< option flag="allowed-hosts" env="MP_ALLOWED_HOSTS" added="v1.31.1" >}}
Comma-separated allowlist of `Host` header values to mitigate DNS-rebinding attacks against the API and websocket ([see docs](../http/#dns-rebinding-mitigation)).
When unset (the default), any `Host` header is accepted.
{{< /option >}}

{{< option flag="webroot" env="MP_WEBROOT" default="/" >}}
Set the webroot for web UI & API, for example `mail` would result in `http://0.0.0.0:8025/mail/`.
{{< /option >}}

{{< option flag="ui-auth-file" env="MP_UI_AUTH_FILE" >}}
Specify a password file for web UI & API basic authentication ([see docs](../http/)).
{{< /option >}}

{{< option flag="ui-tls-cert" env="MP_UI_TLS_CERT" >}}
TLS certificate for web UI & API (ie: [HTTPS](../http/)). This option requires the `--ui-tls-key` argument or `MP_UI_TLS_KEY` environment variable to be set.
{{< /option >}}

{{< option flag="ui-tls-key" env="MP_UI_TLS_KEY" >}}
TLS key for web UI & API (ie: [HTTPS](../http/)). This option requires the `--ui-tls-cert` argument or `MP_UI_TLS_CERT` environment variable to be set.
{{< /option >}}

{{< option flag="api-cors" env="MP_API_CORS" >}}
Specify one or more hosts for CORS Access-Control-Allow-Origin to permit cross-domain browser requests to the API ([see docs](../http/#cors-configuration)).
{{< /option >}}

{{< option flag="block-remote-css-and-fonts" env="MP_BLOCK_REMOTE_CSS_AND_FONTS" default="false" >}}
Block all browser access to remote CSS and fonts imported via message stylesheets.
Mailpit uses the HTTP Content Security Policy (CSP) method to block these. This does not block remote images or clicking on external links.
{{< /option >}}

{{< option flag="allow-internal-http-requests" env="MP_ALLOW_INTERNAL_HTTP_REQUESTS" default="false" added="v1.29.2" >}}
Allow Link Check, HTML Check and UI Screenshot to access internal (non-public) IPs when checking links or fetching remote assets (images, stylesheets, etc.). This is required for those features to work in test environments that use internal hostnames or IPs. Use caution in production - enabling this could allow SSRF (Server‑Side Request Forgery) if your Mailpit UI or SMTP are reachable by untrusted users.
{{< /option >}}

{{< option flag="disable-link-check-rate-limit" env="MP_DISABLE_LINK_CHECK_RATE_LIMIT" default="false" added="v1.30.3" >}}
Disable the rate limit for link checking ([see docs](../../usage/link-check/#rate-limiting)).
{{< /option >}}

{{< option flag="enable-spamassassin" env="MP_ENABLE_SPAMASSASSIN" default="false" >}}
Enable SpamAssassin integration for message spamminess score. Accepts `<host>:<port>`, `unix:<path>` to connect via a Unix socket, or `postmark` to use the hosted Postmark service ([see docs](../spamassassin/)).
{{< /option >}}

{{< option flag="enable-rspamd" env="MP_ENABLE_RSPAMD" default="false" added="v1.33.0" >}}
Enable Rspamd integration for message spamminess score. Accepts `<host>:<port>` or a URL, optionally including the password as `https://<password>@<host>:<port>` ([see docs](../rspamd/)).
{{< /option >}}

{{< option flag="allow-untrusted-tls" env="MP_ALLOW_UNTRUSTED_TLS" default="false" >}}
Do not verify HTTPS certificates for either link checker & screenshot generation.
{{< /option >}}

{{< option flag="disable-http-compression" env="MP_DISABLE_HTTP_COMPRESSION" default="false" >}}
Disable HTTP compression support in the web UI and API ([see docs](../compression/)).
{{< /option >}}

{{< option flag="hide-delete-all-button" env="MP_HIDE_DELETE_ALL_BUTTON" default="false" added="v1.25.0" >}}
Hides the "Delete all" button in the web UI. This can be useful if you explicitly do not want your users to use this feature
([see docs](../../usage/deleting-messages/#manually-deleting-messages)).
{{< /option >}}

{{< option flag="send-api-auth-file" env="MP_SEND_API_AUTH_FILE" added="v1.26.0" >}}
Specify a password file for Send API authentication ([see docs](../http/#send-api-endpoint-dedicated-authentication)). This provides separate authentication credentials specifically for the `/api/v1/send` endpoint.
{{< /option >}}

{{< option flag="send-api-auth-accept-any" env="MP_SEND_API_AUTH_ACCEPT_ANY" default="false" added="v1.26.0" >}}
Accept any username and password for the Send API endpoint, including none ([see docs](../http/#send-api-endpoint-dedicated-authentication)). This option cannot be used together with `--send-api-auth-file`.
{{< /option >}}

## SMTP server

{{< option flag="smtp" env="MP_SMTP_BIND_ADDR" default="0.0.0.0:1025" >}}
SMTP bind interface and port.
{{< /option >}}

{{< option flag="smtp-auth-file" env="MP_SMTP_AUTH_FILE" >}}
Specify a password file for SMTP authentication ([see docs](../smtp/)).
{{< /option >}}

{{< option flag="smtp-auth-accept-any" env="MP_SMTP_AUTH_ACCEPT_ANY" default="false" >}}
Accept any SMTP username and password, including none. Use this to basically allow anything.
{{< /option >}}

{{< option flag="smtp-tls-cert" env="MP_SMTP_TLS_CERT" >}}
TLS certificate for SMTP STARTTLS. This option requires the `--smtp-tls-key` argument or `MP_SMTP_TLS_KEY` environment variable to be set.
{{< /option >}}

{{< option flag="smtp-tls-key" env="MP_SMTP_TLS_KEY" >}}
TLS key for SMTP STARTTLS. This option requires the `--smtp-tls-cert` argument or `MP_SMTP_TLS_CERT` environment variable to be set.
{{< /option >}}

{{< option flag="smtp-require-starttls" env="MP_SMTP_REQUIRE_STARTTLS" default="false" >}}
Require all SMTP clients to use STARTTLS encryption. If set to true, the only allowed commands are
NOOP, EHLO, STARTTLS and QUIT (as specified in RFC 4954) until the connection is upgraded to STARTTLS.
{{< /option >}}

{{< option flag="smtp-require-tls" env="MP_SMTP_REQUIRE_TLS" default="false" >}}
Require all SMTP clients to use SSL/TLS encryption. If set to true, all connections to the SMTP server must be
handled over TLS. This is different to STARTTLS which requires the initial connection to be unencrypted.
Note that this option disables STARTTLS and may reduce client compatibility.
{{< /option >}}

{{< option flag="smtp-tls-session-tickets" env="MP_SMTP_TLS_SESSION_TICKETS" default="false" added="v1.35.0" >}}
Send TLS session tickets to SMTP clients (STARTTLS and SSL/TLS), so they can resume TLS sessions instead of doing a full handshake on every connection.
They are off by default because some clients, such as Microsoft's outbound mail servers (Exchange Online and Azure Communication Services Email),
have been reported to abort a TLS 1.3 handshake when the session ticket arrives before they have sent their Finished message, and then deliver without encryption.
{{< /option >}}

{{< option flag="smtp-auth-allow-insecure" env="MP_SMTP_AUTH_ALLOW_INSECURE" default="false" >}}
Typically either STARTTLS or TLS is enforced for all SMTP authentication. This option allows insecure PLAIN & LOGIN SMTP authentication when using STARTTLS.
{{< /option >}}

{{< option flag="smtp-strict-rfc-headers" env="MP_SMTP_STRICT_RFC_HEADERS" default="false" >}}
Force Mailpit to return an SMTP error if the message headers contain line breaks which are not `\r\n` (`\r\r\n` or `\n` on its own), a `\r` on its own, or whitespace between the name of a header and its colon (`From : a@example.com`, which only RFC 5322's obsolete syntax allows).
By default Mailpit will silently fix `\r\r\n`, `\n` and the whitespace in the headers (incorrect line breaks are generated by some broken sendmail clients, see related [Github issue](https://github.com/axllent/mailpit/issues/87)), so that the headers are the same to everything which reads the message. The message body is stored exactly as it was received.
A `\r` on its own is not a line break in the headers (RFC 5321 and 5322 only have `\r` and `\n` together), and Go and Postfix read it as text, so Mailpit leaves it as it is: `Subject: one\rBcc: x` is a single `Subject` header. A `\n` which is followed by something which is not a header (or a folded continuation line) leaves a malformed header, and the message is rejected as it would be with any other malformed header.
Whatever this option is set to, when a message is relayed or forwarded to another SMTP server every line break in it, in the body as well as the headers, is sent as `\r\n` as SMTP requires, and a `\r` on its own in the headers is sent as a space. A `\r` on its own could otherwise be read by the server as a line break, which could end the message early (for example at `\r.\r\n`), and have the rest of it read as SMTP commands.
{{< /option >}}

{{< option flag="smtp-max-recipients" env="MP_SMTP_MAX_RECIPIENTS" default=100 >}}
Maximum number of SMTP recipients allowed per message.
{{< /option >}}

{{< option flag="smtp-allowed-recipients" env="MP_SMTP_ALLOWED_RECIPIENTS" >}}
Only allow SMTP recipients matching a regular expression. Use this to restrict incoming mail to only those sent to a pre-defined list.
An example would be `--smtp-allowed-recipients '@example.com$'` to only allow emails sent to recipients ending in `@example.com`.
{{< /option >}}

{{< option flag="smtp-ignore-rejected-recipients" env="MP_SMTP_IGNORE_REJECTED_RECIPIENTS" added="v1.27.4" >}}
Silently ignore messages sent to rejected recipients (see `smtp-allowed-recipients`).
Messages to rejected recipients still receive a `250 OK` response, however the messages are ignored internally.
{{< /option >}}

{{< option flag="smtp-disable-rdns" env="MP_SMTP_DISABLE_RDNS" default="false" >}}
Disable SMTP reverse DNS lookups.
SMTP will by default try resolve the hostname of the IP address of the connecting client, however in test networks this can sometimes be problematic
causing delays for every message delivered.
{{< /option >}}

## SMTP relay

{{< option flag="smtp-relay-config" env="MP_SMTP_RELAY_CONFIG" >}}
SMTP configuration file to enable message relay/release ([see docs](../smtp-relay/)). Alternatively the entire configuration can be passed via [environment variables](../smtp-relay/#setting-via-environment).
{{< /option >}}

{{< option flag="smtp-relay-all" env="MP_SMTP_RELAY_ALL" default="false" >}}
**Automatically** relay **all** incoming messages via external SMTP server ([see docs](../smtp-relay/#automatically-relay-all-messages)).
Use with extreme caution!
{{< /option >}}

{{< option flag="smtp-relay-matching" env="MP_SMTP_RELAY_MATCHING" >}}
**Automatically** relay some incoming messages to **matching** recipients via external SMTP server ([see docs](../smtp-relay/#automatically-relay-some-messages)).

This will only relay to recipients matching a regular expression, and cannot be used in conjunction with `--smtp-relay-all`.
An example would be `--smtp-relay-matching '(user1@host1\.com|user2@host2\.com|@host3\.com)$'`.
{{< /option >}}

## SMTP forwarding

{{< option flag="smtp-forward-config" env="MP_SMTP_FORWARD_CONFIG" added="v1.22.0" >}}
SMTP configuration file to enable message forwarding ([see docs](../smtp-forward/)). Alternatively the entire configuration can be passed via [environment variables](../smtp-forward/#setting-via-environment).
{{< /option >}}

## Chaos

{{< option flag="enable-chaos" env="MP_ENABLE_CHAOS" default="false" added="v1.22.0" >}}
Enable Chaos functionality (API / web UI) ([see docs](../../integration/chaos/)).
{{< /option >}}

{{< option flag="chaos-triggers" env="MP_CHAOS_TRIGGERS" added="v1.22.0" >}}
Set the runtime Chaos triggers ([see docs](../../integration/chaos/)).
{{< /option >}}

## POP3 server

{{< option flag="pop3" env="MP_POP3_BIND_ADDR" default="0.0.0.0:1110" >}}
POP3 server bind interface and port.
{{< /option >}}

{{< option flag="pop3-auth-file" env="MP_POP3_AUTH_FILE" >}}
Specify a password file for POP3 authentication ([see docs](../pop3/)).

**Note**: this option is required to enable the POP3 server, or alternatively credentials can be specified via an [environment variable](../pop3/).
{{< /option >}}

{{< option flag="pop3-tls-cert" env="MP_POP3_TLS_CERT" >}}
TLS certificate for POP3 SSL/TLS. This option requires the `--pop3-tls-key` argument or `MP_POP3_TLS_KEY` environment variable to be set.
{{< /option >}}

{{< option flag="pop3-tls-key" env="MP_POP3_TLS_KEY" >}}
TLS key for POP3 SSL/TLS. This option requires the `--pop3-tls-cert` argument or `MP_POP3_TLS_CERT` environment variable to be set.
{{< /option >}}

## Tagging

{{< option flag="tag" env="MP_TAG" >}}
Auto-tag new messages matching filters ([see docs](../../usage/tagging/#set-filters-using---tag)).
{{< /option >}}

{{< option flag="tags-config" env="MP_TAGS_CONFIG" >}}
Load tags filters from yaml configuration file ([see docs](../../usage/tagging/#set-filters-using-a-config)).
{{< /option >}}

{{< option flag="tags-title-case" env="MP_TAGS_TITLE_CASE" default="false" >}}
Enforces TitleCasing for all newly-created tags ([see docs](../../usage/tagging/#enforcing-titlecase)).
{{< /option >}}

{{< option flag="tags-disable" env="MP_TAGS_DISABLE" >}}
Disable specific auto-tagging. This option takes a comma-separated list of options ([see docs](../../usage/tagging/#disable-auto-tagging)).
{{< /option >}}

{{< option flag="tags-username" env="MP_TAGS_USERNAME" default="false" added="v1.26.2" >}}
Automatically tag messages with the authenticated username (SMTP or HTTP). Useful for multi-user environments to easily filter and identify messages by user. When enabled, a tag matching the username will be added to each message sent by an authenticated user.
{{< /option >}}

## Prometheus metrics

{{< option flag="enable-prometheus" env="MP_ENABLE_PROMETHEUS" default="false" added="v1.26.0" >}}
Enable Prometheus metrics. Set to `true` to serve metrics on the main web UI port at `/metrics`,
or specify a bind address (e.g., `0.0.0.0:9090`) to run a separate metrics server ([see docs](../prometheus/)).
{{< /option >}}

## Webhook

{{< option flag="webhook-url" env="MP_WEBHOOK_URL" >}}
Call a webhook when new messages are received ([see docs](../../integration/webhook/)), eg: `--webhook-url https://example.com/webhook.php`.
{{< /option >}}

{{< option flag="webhook-limit" env="MP_WEBHOOK_LIMIT" default="1" >}}
Rate limited webhook requests per second.
To prevent potentially overloading the webhook server, this is rate limited by default to a maximum of 1 request per second ([see docs](../../integration/webhook/)).
{{< /option >}}

{{< option flag="webhook-delay" env="MP_WEBHOOK_DELAY" default="0" added="v1.29.0" >}}
Delay in seconds before sending webhook requests.
{{< /option >}}
