## Usage Examples

### Example 1: Quarterly Report Archive

**What you say to Claude:**
"Create a Q1-2026 folder under Archives, find all files named 'Q1' across Kiteworks, move them there, and give me a summary"

**What happens:**
1. `search_files_and_folders` finds the Archives folder → `create_folder` creates Q1-2026 inside it
2. `search_files_and_folders` finds all files matching "Q1" across your Kiteworks instance
3. `move_file` moves all matched files into the new Q1-2026 folder in a single batch
4. Claude summarizes: "Created Archives/Q1-2026 and moved 8 files (3 reports, 2 spreadsheets, 3 presentations)"

### Example 2: Draft Cleanup

**What you say to Claude:**
"Find all files with 'draft' in the name, show me what you find, and delete the ones older than 6 months"

**What happens:**
1. `search_files_and_folders` finds all files matching "draft"
2. `get_file_metadata` retrieves dates for each file; Claude filters to those older than 6 months
3. Claude presents the list and asks for confirmation
4. `delete_file` soft-deletes the confirmed files in batch
5. Claude summarizes: "Found 14 draft files. Deleted 9 files older than 6 months (recoverable until retention expires). 5 recent drafts kept."

### Example 3: Sensitive Data Audit

**What you say to Claude:**
"Search for any files named 'passwords', 'credentials', or 'secrets' and tell me where they are stored"

**What happens:**
1. `search_files_and_folders` runs three searches across your Kiteworks instance
2. `get_file_metadata` retrieves owner, location, and sharing status for each match
3. Claude produces an audit report: "Found 3 potentially sensitive files: passwords.xlsx in Shared/IT (owner: admin, shared), credentials.txt in My Folder (owner: you, private), secrets.env in DevOps/Config (owner: devops-lead, shared with 4 users). Recommend moving these to a restricted folder or deleting them."

### Example 4: Compliance Review with Forms

**What you say to Claude:**
"Create a vendor compliance checklist form with sections for data handling, security certifications, and incident response procedures"

**What happens:**
1. `get_form_schema` retrieves the form schema so Claude understands the format
2. Claude builds a structured form with dropdown, checkbox, and text fields across three sections
3. Claude generates an HTML preview for your review
4. After approval, `create_form` uploads the form to Kiteworks and returns the editor link
5. Claude responds: "Vendor compliance form created with 15 fields across 3 sections. Preview and edit at: https://your.kiteworks.domain/advancedform/..."

### Example 5: Project Handover

**What you say to Claude:**
"Reorganize the Alpha Project folder: create subfolders for Contracts, Deliverables, and Correspondence, then sort all files into the right subfolder based on their names"

**What happens:**
1. `search_files_and_folders` locates the Alpha Project folder
2. `create_folder` creates three subfolders (Contracts, Deliverables, Correspondence)
3. `list_folder_contents` lists all files in the Alpha Project root
4. `get_file_metadata` inspects each file; Claude classifies by name patterns (e.g., "SOW-*" → Contracts, "*-deliverable-*" → Deliverables, "email-*" → Correspondence)
5. `move_file` moves each group of files into the appropriate subfolder
6. Claude summarizes: "Organized 23 files into 3 subfolders: Contracts (7), Deliverables (11), Correspondence (5)"

### Example 6: Collect and Download Deliverables for Review

**What you say to Claude:**
"Find all files with 'deliverable' in the name from the last 30 days, download them to my ./review folder, and create a summary document listing each file with its size and date"

**What happens:**
1. `search_files_and_folders` finds all files matching "deliverable"
2. `get_file_metadata` retrieves size and dates; Claude filters to the last 30 days
3. `download_file_to_path` downloads each file to ./review/; a file already there is refused unless Claude passes `overwrite: true` with destructive tools enabled, and then you are asked first
4. Claude generates a Markdown summary table and `upload_file_from_path` uploads it as review-summary.md to the same Kiteworks folder
5. Claude responds: "Downloaded 6 deliverables (47 MB total) to ./review/ and uploaded review-summary.md with the index"
