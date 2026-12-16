# Note
* Contents are subject to change without notice.
* STAR MICRONICS CO., LTD. has taken every measure to provide accurate information, but assumes no liability for errors or omissions.
* STAR MICRONICS CO., LTD. is not liable for any damages resulting from the use of information contained in this manual.
* Reproduction in whole or in part is prohibited.

# FAQ

## How can I request an investigation into an app crash?

> [!NOTE]
> This information applies to StarXpand SDK for iOS version 2.14.0 and later.

If your app uses the StarIO10 framework and crashes, and you would like us to investigate, please follow these steps:

1. Locate the dSYM corresponding to the build of your app that crashed.
2. Use it to symbolicate the entire crash log.
3. After symbolication, redact any information you do not wish to share.
4. Send the symbolicated crash log to our support team as described below.

Send the log data to the support team for your region via the [Global Gateway | STAR MICRONICS CO., LTD.](https://starmicronics.com/global/) To help us investigate, please retain the stack trace related to StarIO10 wherever possible. Please also include the SDK version and the circumstances in which the crash occurred.

Because the log contains symbol information, please send your request privately to the support team rather than through a GitHub issue.