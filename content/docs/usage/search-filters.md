---
title: Using search filters
description: Advanced search filtering in Mailpit via the web UI and API
section: usage
weight: 1
---

The Mailpit search has a number of features, including filtering by `To`, `From`, `Subject`, read/unread status, attachment status, as well as excluding terms by prefixing the term with either a `!` or `-`. Searches are **not** case sensitive ([see note](#search-casing)).

## Examples

-   `john doe` - contains the words "john" and "doe" (any order)
-   `"john doe"` - contains the phrase "john doe" (exact match)
-   `to:"john doe"` - has "john doe" in the "To" field
-   `from:"john doe"` - has "john doe" in the "From" field
-   `cc:"john doe"` - has "john doe" in the "Cc" field
-   `bcc:"john doe"` - has "john doe" in the "Bcc" field
-   `reply-to:"john doe"` - has "john doe" in the "Reply-To" field
-   `addressed:"john doe"` - has "john doe" in any of the "From", "To", "Cc", "Bcc" or "Reply-To" fields
-   `subject:"john doe"` - has "john doe" in the subject line
-   `message-id:12345.678910.JavaMail.j2ee@localhost` - search by Message-Id
-   `tag:host-1` - messages tagged with `host-1`

## Combining filters

Search filters can be combined:

-   `john !doe` - contains "john" but not "doe"
-   `subject:invoice !from:admin@example.com is:tagged` - contains "invoice" in the subject, has at least one tag, but excludes any from "admin@example.com"

## Special filters

-   `is:read` - with read status
-   `is:unread` - with unread status (same as `!is:read`)
-   `has:attachment` - contains an attachment
-   `!has:attachment` - does not contain an attachment
-   `has:inline` - contains an inline image
-   `!has:inline` - does not contain an inline image
-   `is:tagged` - messages having at least one tag
-   `!is:tagged` - messages having no tags
-   `larger:2M` - messages of at least 2MB (valid units are `K`, `KB`, `M` & `MB`)
-   `smaller:1.5MB` - messages smaller than 1.5MB (valid units are `K`, `KB`, `M` & `MB`)
-   `before:2024/04/01` - messages before 1 April 2024 ([see notes](#searching-by-date))
-   `after:2024/04/01` - messages on or after 1 April 2024 ([see notes](#searching-by-date))

## Searching by date

Mailpit can filter for messages older (`before:<date>`) or newer (`after:<date>`) than dates, however there are a few important things to note. Whilst date (and optional time) formatting is fairly flexible ([see examples](https://github.com/araddon/dateparse?tab=readme-ov-file#extended-example)), a date like `01/04/2024` is interpreted in the US format (ie: `mm/dd/yyyy`). To prevent confusion it is advised to use the `yyyy/mm/dd` format.

The web UI will also pass on your local [timezone identifier](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) set by your PC as there is no guarantee that the Mailpit server is running in the same timezone as you (eg: Docker runs by default in UTC unless manually set).
The timezone identifier can be changed in the Mailpit web UI settings.

The `after:` date is inclusive and the `before:` date is exclusive, so a message dated exactly at the given date and time matches `after:` but not `before:`. A date without a time is treated as midnight at the start of that day, so `before:2024/04/01` matches messages up to the end of 31 March 2024, and `after:2024/04/01` matches messages from the start of 1 April 2024. The negated forms are the exact opposite: `!before:<date>` is equivalent to `after:<date>`, and `!after:<date>` is equivalent to `before:<date>`.

A search with a date which cannot be understood, or with an invalid timezone identifier, returns an error rather than ignoring the date, so it never matches (or deletes) more messages than you asked for.

Deleting or marking the messages of a search, and [tag filters](../tagging/#tag-filters), also need the search to have something to search for: a search such as `subject:` (with nothing after it) or `,` returns an error instead of matching every message.

## Search casing

Searches are not case sensitive, including for non-ASCII characters such as `Ä`, `Ø` or `И`. This applies to general searches (`"Diese Äpfel"` will find `"diese äpfel"`) as well as header searches (`from:"ÄRGER"` will find `"Ärger Öl"`, and `subject:"diese äpfel"` will find `"Diese Äpfel"`).

Characters with special case rules are matched too, for example `STRASSE` will find `"Straße"`, and `ΟΔΥΣΣΕΎΣ` will find `"Οδυσσεύς"` (Greek final sigma).

Accents are not ignored, so `cafe` will not find `"café"`.
