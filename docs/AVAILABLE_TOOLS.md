## Available Tools

The MCP Server exposes the following tools to AI assistants. A tool is available only when the OAuth application grants the scopes it needs (see [Configure Scopes](DEPLOYMENT_GUIDE.md#configure-scopes)).

Destructive tools, which can delete or move data, send email with your files or messages, change access or run admin actions, are removed by `KW_MCP_DISABLE_DESTRUCTIVE_TOOLS`. In STDIO mode (CLI and Claude Desktop extension) they need `--enable-destructive-tools`, which also lets `download_file_to_path` overwrite local files. `request_file_upload` is not destructive: it emails only an upload link, no Kiteworks content.

### File Operations — Path-Based (STDIO Mode Only)
- **`download_file_to_path`**: Download a file from Kiteworks to local filesystem by file ID. An existing local file is only replaced with `overwrite: true`, after confirmation, and only when destructive tools are enabled; a read-only file is refused. Anything inside the Allowed Folder can be written, so point it at a dedicated download folder
- **`upload_file_from_path`**: Upload a file from local filesystem to a Kiteworks folder

### File Operations — Content-Based (All Modes)
- **`read_file_contents`**: Read text file contents into conversation context as UTF8 (not for local download)
- **`create_file_from_content`**: Create a file in Kiteworks from content in conversation context (not for local upload)

### File Operations — Metadata (All Modes)
- **`get_file_metadata`**: Retrieve file metadata by ID
- **`get_file_download_link`**: Get a browser download link for a file by ID
- **`rename_file`**: Rename a file by ID
- **`move_file`**: Move one or more files to a different folder
- **`copy_file`**: Copy one or more files into a folder, leaving the originals in place
- **`delete_file`**: Delete one or more files (with confirmation)

### Folder Operations
- **`list_root_folders`**: Fetch top-level folders with optional filtering
- **`list_folder_contents`**: Fetch folder contents by parent ID with filtering
- **`create_folder`**: Create a new folder with specified options
- **`rename_folder`**: Rename a folder by ID
- **`move_folder`**: Move a folder to a different parent folder
- **`delete_folder`**: Delete one or more folders and their contents (with confirmation)
- **`request_file_upload`**: Request files from recipients into a Kiteworks folder via an email invitation with an upload link (with confirmation that shows the first recipients, the subject and the message). Recipients are bare ASCII addresses; the subject is limited to 255 bytes and the message to 2000 bytes

### Folder & File Access
- **`list_folder_or_file_access`**: Show who has access to a Kiteworks folder or file (its members), including their role and how access was granted (set `target_type` to `folder` or `file`)
- **`manage_folder_or_file_access`**: Share a folder or file, or change or remove access: add, update, or remove members, chosen by `action`. Folders take exactly one target ID; `add` on files supports sharing multiple files with the same members in one call. Every action needs confirmation. Omitting the member on `remove` (files only) removes every member at once

### Activity
- **`list_folder_or_file_activity`**: Activity on one file or folder (`fileId` or `folderId`, optionally `nested`): who viewed, downloaded or changed it, with structured file, folder and user IDs, date range, search and pagination (`nextOffset`)
- **`list_my_activity`**: Your own actions with files, folders and mail, with date range, type, search and pagination (`nextOffset`; a page can hold fewer or more than `limit` entries, even none, while there is more). Logins are only in `search_audit_log`. Requires the Activities and Users `READ` scopes

Both return full entries by default; `compact=true` drops `data` and `permissions` and keeps id, time, event, type, message, user and success.

### Search Operations
- **`search_files_and_folders`**: Find files and folders by name (`path_contains`), or files by content (`content_contains`), not both in one call. `search_type` narrows to `files` or `folders`; `limit` applies per type

### Email
- **`list_emails`**: List Kiteworks mail messages with optional filters (bucket, status, read state, sender, shared mailbox) and pagination
- **`get_email`**: Retrieve a single mail message by ID, including subject, plain-text body (capped at 64 KB), sender, status, AV/DLP scan status, recipients, and attachments. Marks the message as read
- **`get_email_counts`**: Count the user's emails (draft, inbox, inbox unread, outgoing and its sub-counts, trash)
- **`compose_email`**: Compose, edit, and check a secure Kiteworks message. Writes it to a server-side draft and validates it against Kiteworks policy and, for `acl=otp`, whether recipients have a phone number on file; returns a `validationId` to reuse on later calls and on `send_email`. Calling this and stopping is how a message is saved without sending; each call without a `validationId` leaves another draft behind
- **`send_email`**: Send a message `compose_email` has already drafted. Takes only that `validationId` (plus an optional `id` cross-check) — no message content, so it sends the draft exactly as validated. Requires confirmation
- **`get_email_tracking`**: For up to 50 known email IDs, show per recipient whether they opened the email and viewed or downloaded each attachment, with first times; the email status counts recipients only. Works for email you sent, sent from a shared mailbox you belong to, or granted tracking access to
- **`list_email_tracking`**: The same tracking for all email you sent in a period, or with `sharedMailbox` (email address or ID) all email sent from that shared mailbox, paged by `nextOffset` (a page that runs out of time ends early and the next one continues there); `filter=not_downloaded` returns only emails no recipient downloaded from. Needs Shared Mailboxes `READ` besides Mail `READ`

### Forms
- **`create_form`**: Generate Kiteworks Secure Data Forms from templates with preview links
- **`get_form_schema`**: Retrieve the JSON schema for form creation

### User Operations
- **`get_current_user`**: Get current Kiteworks user information
- **`find_user_by_email`**: Find a Kiteworks user by their exact email address, returning display name and UUID
- **`search_ldap_users`**: Search the configured LDAP/Active Directory by email or display name

### Risk Policies
- **`list_risk_policies`**: Retrieve all Kiteworks risk policies (read-only)

### Admin — User Management
- **`search_users`**: Search users by email/name substring, status flags and creation date, with sorting and pagination; deleted users are excluded by default, or listed alone with deleted=true
- **`get_user`**: Retrieve detailed information about a single user by UUID (profile, quota, features, device installs, sessions, status)
- **`create_user`**: Create a new user (email and sendNotification required; optional name, profile, verified flag, admin-set password)
- **`update_user`**: Update mutable fields on a user (name, password, suspended, verified, deactivated, active)
- **`reset_user_totp`**: Delete TOTP/authenticator secrets for one or more users, forcing re-enrollment

### Admin — Shared Mailboxes
- **`list_shared_mailboxes`**: List shared mailboxes with optional filters and pagination
- **`create_shared_mailbox`**: Convert an existing user into a shared mailbox and assign initial members
- **`delete_shared_mailbox`**: Permanently delete one or more shared mailboxes (irreversible)
- **`update_shared_mailbox_members`**: Replace the full member list of a shared mailbox

### Admin — Activity Logs
- **`search_audit_log`**: Admin activity log for up to 30 days, filtered by event category, object or user, with pagination (`nextOffset`). Compact by default; `compact=false` adds the detail the admin console shows for an expanded entry (subject, files, recipients, user agent)

### Admin — User Profiles
- **`list_user_profiles`**: List all user profiles (numeric ID and name)
- **`get_user_profile`**: Retrieve a single user profile by numeric ID
- **`check_user_profile_mapping`**: Show which user profile the mapping rules would assign to a username or email (a profile set by hand or by SSO takes precedence), with the matching rules and their match messages; `includeNoMatch` also lists the rules that did not match
- **`list_users_in_profile`**: List the users in a user profile, with email/name substring and status filters, sorting and pagination
- **`create_user_profile`**: Create a new user profile
- **`assign_users_to_profile`**: Assign one or more users (`userIds`, all currently in the same profile) to a profile (`profileId`), with data-retention controls for demotions. Requires Admin `READ` and `UPDATE`
