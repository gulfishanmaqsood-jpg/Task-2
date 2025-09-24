# Task-2
Downloaded a sample phishing email
Examined the sender's address which doesn't seem to be genuine.
Identified header field for discrepancies - microsoft.secure-notice@micros0ft-support.com. Looks like Microsoft, but the domain micros0ft-support.com is not legitimate — the "o" is actually a zero, a classic phishing trick.
<reply-to@randomdomain.com>. This often differs from the "From" address. If it doesn’t match Microsoft’s real domain, it's a red flag.
What Legitimate Headers Should Look Like (from Microsoft)

From: support@microsoft.com

Return-Path: matches the sending domain

Received: from Microsoft IP ranges (e.g., outlook.com, microsoft.com)
Checked for suspicious links and attachments in the email which could be malicious.
URLs are mismatched.
Presence of spelling or grammar errors.
