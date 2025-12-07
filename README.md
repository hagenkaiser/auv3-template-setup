# AUv3 Template Setup Script

A setup script for creating new AudioKit AUv3 instrument projects from the [AudioKitTemplate](https://github.com/hagenkaiser/AudioKitTemplate).

## Quick Start

```bash
curl -fsSL https://raw.githubusercontent.com/hagenkaiser/auv3-template-setup/main/setup-template.sh | bash
```

Or download and run manually:

```bash
curl -O https://raw.githubusercontent.com/hagenkaiser/auv3-template-setup/main/setup-template.sh
chmod +x setup-template.sh
./setup-template.sh
```

## What It Does

The script will prompt you for:

- **Project name** (default: `MySynth`)
- **Bundle identifier prefix** (default: `com.yourcompany`)
- **Manufacturer code** - 4-character Audio Unit identifier (default: `TEST`)
- **Subtype code** - 4-character Audio Unit subtype (default: `syn1`)
- **Destination directory** (default: current directory)

Then it will:

1. Clone the AudioKit AUv3 template
2. Rename all files and directories to match your project name
3. Update all references in Swift, plist, and project files
4. Initialize a fresh git repository

## Requirements

- Git
- macOS (uses BSD sed)

## Related

- [AudioKitTemplate](https://github.com/hagenkaiser/AudioKitTemplate) - The template this script uses
