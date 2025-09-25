# Shell Script Recipes

A collection of useful shell scripts for various tasks.

## Scripts

- `foreach-compress-files.sh` - Batch compresses files with password protection using WinRAR

## foreach-compress-files.sh

This script compresses all files with a specified extension in a given directory using WinRAR with password protection.

### Usage

```bash
./foreach-compress-files.sh <folder-path> <file-extension> <password>
```

### Parameters

- `folder-path` - Directory containing files to compress
- `file-extension` - File extension to filter (without dot, e.g., "txt", "pdf")
- `password` - Password for the compressed archives

### Requirements

- Windows environment with WinRAR installed
- WinRAR executable path: `C:\Program Files\WinRAR\Rar.exe`
- The script creates a symbolic link to rar.exe in System32 for easier access

### Example

```bash
./foreach-compress-files.sh /path/to/files pdf mypassword123
```

This will compress all PDF files in the specified directory into individual password-protected RAR archives.
