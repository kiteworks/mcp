## Available Tools

The MCP Server exposes the following tools to AI assistants:

### File Operations — Path-Based (STDIO Mode Only)
- **`download_file_to_path`**: Download a file from Kiteworks to local filesystem by file ID
- **`upload_file_from_path`**: Upload a file from local filesystem to a Kiteworks folder

### File Operations — Content-Based (All Modes)
- **`read_file_contents`**: Read text file contents into conversation context as UTF8 (not for local download)
- **`create_file_from_content`**: Create a file in Kiteworks from content in conversation context (not for local upload)

### File Operations — Metadata (All Modes)
- **`get_file_metadata`**: Retrieve file metadata by ID
- **`rename_file`**: Rename a file by ID
- **`move_file`**: Move one or more files to a different folder
- **`delete_file`**: Delete one or more files (with confirmation)

### Folder Operations
- **`get_top_folders`**: Fetch top-level folders with optional filtering
- **`get_folder_children`**: Fetch folder contents by parent ID with filtering
- **`create_folder`**: Create a new folder with specified options
- **`rename_folder`**: Rename a folder by ID
- **`move_folder`**: Move a folder to a different parent folder
- **`delete_folder`**: Delete one or more folders and their contents (with confirmation)

### Search Operations
- **`search`**: Search folders and/or files by name
- **`search_folders`**: Search folders only by name
- **`search_files`**: Search files only by name or content

### Forms
- **`create_form`**: Generate Kiteworks Secure Data Forms from templates with preview links
- **`get_create_form_schema`**: Retrieve the JSON schema for form creation

### User Operations
- **`get_user_info_whoami`**: Get current Kiteworks user information
