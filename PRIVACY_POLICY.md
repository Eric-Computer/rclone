Privacy Policy

Last Updated: December 16, 2026

1. Overview

This Privacy Policy applies to the personal Google OAuth application ("Application") created solely to authenticate the command-line tool rclone with the owner's personal Google Drive account. This Application is intended exclusively for private, single-user use and is not available to the general public.

2. Information Accessed

When authenticating via Google OAuth 2.0, the Application requests access to:
• Google Drive Data: File names, metadata, and file contents strictly to perform user-initiated storage operations (such as syncing, copying, moving, listing, or deleting files).
• Authentication Tokens: OAuth 2.0 access and refresh tokens required to maintain an authorized session between rclone and Google Drive.
• Basic Profile Information: Your Google account email address, used locally to identify the configured remote account.

3. How Information Is Used

All accessed data is processed locally on your device by the rclone client to execute file management commands that you explicitly initiate. No automated profiling, advertising, or background data mining takes place.

4. Data Storage and Security

• Local Storage: OAuth tokens and configuration details are stored locally on your machine within your rclone.conf file.
• No External Servers: This Application does not operate any backend servers or databases. File contents pass directly between your local machine and Google's APIs, held only temporarily in system memory (RAM) during active transfers.

5. Data Sharing and Disclosure

No personal data, file contents, or authentication credentials are sold, rented, or shared with any third parties.

6. Data Retention and Revocation

Your credentials remain on your local machine until you delete them. You can revoke the Application's access to your Google account at any time by:
1. Deleting your local rclone.conf file (or removing the specific remote configuration).
2. Visiting your Google Account security settings under Third-party apps & services and removing access for this Application.

7. Contact Information

If you have questions regarding this Privacy Policy or this personal OAuth client, please contact:
• Name: Eric-Computer
• Email: ericdelimasampaio@gmail.com