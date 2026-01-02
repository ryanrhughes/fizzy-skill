---
name: fizzy
description: Manage Fizzy boards, cards, steps, comments, and reactions via CLI. Use when user asks to create a card, show a board, list tasks, add comments, check off steps, move cards between columns, close or reopen cards, manage backlog, assign users, add tags, or anything related to Fizzy project management.
---

# Fizzy CLI

Manage Fizzy boards, cards, steps, comments and reactions from the command line.

## Quick Start

```bash
# List all boards
fizzy board list | jq '.data[] | {id, name}'

# Show a specific card
fizzy card show 42 | jq '.data | {number, title, status}'

# Create a card
fizzy card create --board 1 --title "New feature"

# Add a comment to a card
fizzy comment create --card 42 --body "<p>Looks good!</p>"

# Check off a step
fizzy step update 123 --card 42 --completed
```

## Command Reference

### Cards
```
fizzy card list            # List cards
  --board ID               # Filter by board ID
  --column ID              # Filter by column ID or pseudo column (not-yet, maybe, done)
  --assignee ID            # Filter by assignee ID
  --tag ID                 # Filter by tag ID
  --indexed-by LANE        # Filter by lane (all, closed, not_now, stalled, postponing_soon, golden)
  --page N                 # Page number
  --all                    # Fetch all pages

fizzy card show NUMBER     # Get card details
fizzy card create          # Create card
  --board ID               # Board ID (required)
  --title TEXT             # Card title (required)
  --description HTML       # Card description
  --description_file PATH  # Read description from file
  --image SIGNED_ID        # Header image signed ID
  --tag-ids IDS            # Comma-separated tag IDs
  --created-at TIMESTAMP   # Custom created_at timestamp

fizzy card update NUMBER   # Update card
  --title TEXT             # Card title
  --description HTML       # Card description
  --description_file PATH  # Read description from file
  --image SIGNED_ID        # Header image signed ID
  --created-at TIMESTAMP   # Custom created_at timestamp

fizzy card close NUMBER    # Close card
fizzy card reopen NUMBER   # Reopen card
fizzy card postpone NUMBER # Mark as not now
fizzy card untriage NUMBER # Send back to triage
fizzy card delete NUMBER   # Delete card

fizzy card column NUMBER   # Move to column
  --column ID              # Column ID (required)

fizzy card assign NUMBER   # Toggle user assignment
  --user ID                # User ID (required)

fizzy card tag NUMBER      # Toggle tag (creates if needed)
  --tag NAME               # Tag name (required)

fizzy card watch NUMBER    # Subscribe to notifications
fizzy card unwatch NUMBER  # Unsubscribe from notifications
```

### Boards
```
fizzy board list           # List boards
  --page N                 # Page number
  --all                    # Fetch all pages

fizzy board show ID        # Get board details

fizzy board create         # Create board
  --name TEXT              # Board name (required)
  --all_access BOOL        # Allow all team members access (true/false)
  --auto_postpone_period N # Auto postpone period in days

fizzy board update ID      # Update board
  --name TEXT              # Board name
  --all_access BOOL        # Allow all team members access (true/false)
  --auto_postpone_period N # Auto postpone period in days

fizzy board delete ID      # Delete board
```

### Columns
```
fizzy column list          # List columns for a board
  --board ID               # Board ID (required)

fizzy column show ID       # Get column details
  --board ID               # Board ID (required)

fizzy column create        # Create column
  --board ID               # Board ID (required)
  --name TEXT              # Column name (required)
  --color COLOR            # Column color

fizzy column update ID     # Update column
  --board ID               # Board ID (required)
  --name TEXT              # Column name
  --color COLOR            # Column color

fizzy column delete ID     # Delete column
```

### Steps (Checklist items)
```
fizzy step show ID         # Get step details

fizzy step create          # Create step
  --card NUMBER            # Card number (required)
  --content TEXT           # Step content (required)
  --completed              # Mark as completed

fizzy step update ID       # Update step
  --card NUMBER            # Card number (required)
  --content TEXT           # Step content
  --completed              # Mark as completed
  --not_completed          # Mark as not completed

fizzy step delete ID       # Delete step
```

### Comments
```
fizzy comment list         # List comments
  --card NUMBER            # Card number (required)
  --page N                 # Page number
  --all                    # Fetch all pages

fizzy comment show ID      # Get comment details

fizzy comment create       # Create comment
  --card NUMBER            # Card number (required)
  --body HTML              # Comment body
  --body_file PATH         # Read body from file
  --created-at TIMESTAMP   # Custom created_at timestamp

fizzy comment update ID    # Update comment
  --card NUMBER            # Card number (required)
  --body HTML              # Comment body
  --body_file PATH         # Read body from file

fizzy comment delete ID    # Delete comment
```

### Reactions
```
fizzy reaction list        # List reactions for a comment
  --card NUMBER            # Card number (required)
  --comment ID             # Comment ID (required)

fizzy reaction create      # Add reaction to a comment
  --card NUMBER            # Card number (required)
  --comment ID             # Comment ID (required)
  --content EMOJI          # Emoji content (required)

fizzy reaction delete ID   # Remove a reaction
```

### Tags
```
fizzy tag list             # List tags
  --page N                 # Page number
  --all                    # Fetch all pages
```

### Users
```
fizzy user list            # List users
  --page N                 # Page number
  --all                    # Fetch all pages

fizzy user show ID         # Show user details
```

### Notifications
```
fizzy notification list    # List notifications
  --page N                 # Page number
  --all                    # Fetch all pages

fizzy notification read ID      # Mark notification as read
fizzy notification read-all     # Mark all notifications as read
fizzy notification unread ID    # Mark notification as unread
```

### Identity
```
fizzy identity show        # Show your identity and accessible accounts
```

### Uploads
```
fizzy upload file PATH     # Upload file for use in cards/comments
```

### Auth
```
fizzy auth login           # Save API token to config file
fizzy auth logout          # Remove saved credentials
fizzy auth status          # Show authentication status
```

Run `fizzy --help` for all flags. Each sub-command also has a `--help` flag.

## Examples

### List cards on a board with key fields
```bash
fizzy card list --board 1 | jq '.data[] | {number, title, status, column: .column.name}'
```

### Create a card with description
```bash
fizzy card create --board 1 --title "Fix login bug" --description "<p>Users can't log in on Safari.</p>"
```

### Move a card to a column
```bash
# First, find column IDs
fizzy column list --board 1 | jq '.data[] | {id, name}'

# Then move the card
fizzy card column 42 --column 5
```

### Add a checklist to a card
```bash
fizzy step create --card 42 --content "Write tests"
fizzy step create --card 42 --content "Update docs"
fizzy step create --card 42 --content "Deploy to staging"
```

### Complete a workflow: create card, add steps, assign, and comment
```bash
# Create the card
CARD=$(fizzy card create --board 1 --title "Implement dark mode" | jq -r '.data.number')

# Add checklist steps
fizzy step create --card $CARD --content "Design color palette"
fizzy step create --card $CARD --content "Update CSS variables"
fizzy step create --card $CARD --content "Add toggle switch"

# Assign a user
fizzy card assign $CARD --user 3

# Add a comment
fizzy comment create --card $CARD --body "<p>Let's aim to finish this by Friday.</p>"
```

### Find stalled or postponed cards
```bash
# Cards marked "not now"
fizzy card list --indexed-by not_now | jq '.data[] | {number, title}'

# Stalled cards
fizzy card list --indexed-by stalled | jq '.data[] | {number, title}'
```

## Output Format

All commands return JSON. Use jq to reduce output.

```bash
# Lists - extract key fields
fizzy card list --board 1 | jq '.data[] | {number, title, status}'
fizzy board list | jq '.data[] | {id, name}'
fizzy column list --board 1 | jq '.data[] | {id, name}'
fizzy user list | jq '.data[] | {id, name}'

# Single item - .data is usually sufficient
fizzy card show 42 | jq '.data'
```

## File Uploads

```bash
fizzy upload file PATH              # Upload a file for use in cards/comments
```

The upload command returns **two different IDs** for different purposes:

```bash
fizzy upload file /path/to/image.png
# Returns: { "signed_id": "...", "attachable_sgid": "..." }
```

| ID | Use For |
|---|---|
| `signed_id` | Card header/background images (via `--image` flag) |
| `attachable_sgid` | Inline images in rich text fields (descriptions, comments) |

### Default Behavior for Image Uploads

- **Card images:** Use inline (via `attachable_sgid` in description) by default. Only use background/header image (`signed_id` with `--image` flag) when the user explicitly mentions "background" or "header".
- **Comment images:** Always inline (via `attachable_sgid`). Comments do not support background images.

### Card Header/Background Image (only when explicitly requested)

**Important:** When creating a card with a background image, upload the image first to get the `signed_id`, then use it when creating the card.

**Validate the file is an image before uploading** for background images:

```bash
# Step 1: Verify file is a valid image type
MIME=$(file --mime-type -b /path/to/header.png)
if [[ ! "$MIME" =~ ^image/ ]]; then
  echo "Error: File is not a valid image (detected: $MIME)"
  exit 1
fi

# Step 2: Upload the image first to get the signed_id
SIGNED_ID=$(fizzy upload file /path/to/header.png | jq -r '.data.signed_id')

# Step 3: Create the card with the background image
fizzy card create --board BOARD_ID --title "Card" --image "$SIGNED_ID"
```

### Inline Images in Rich Text (Descriptions & Comments)

Use `attachable_sgid` in an `<action-text-attachment>` tag:

```bash
SGID=$(fizzy upload file image.png | jq -r '.data.attachable_sgid')
cat > description.html << EOF
<p>See image:</p>
<action-text-attachment sgid="$SGID"></action-text-attachment>
EOF
fizzy card create --board BOARD_ID --title "Card" --description_file description.html
```

**Important:** Each `attachable_sgid` can only be used once. Upload the file again if you need to attach it to multiple cards or comments.

## HTML Formatting

Card descriptions and comments use HTML. For multiple paragraphs, use `<p><br></p>` between them:

```html
<p>First paragraph here.</p>
<p><br></p>
<p>Second paragraph after spacing.</p>
```

## Card Statuses

| Status | Description |
|--------|-------------|
| `published` | Active/open cards |
| `closed` | Completed cards |
| `not_now` | Postponed cards (marked as not ready) |

## Instructions

1. **Determine the action** - What does the user want to do? (list, create, update, move, close, etc.)
2. **Use the Command Reference** - Match the action to the exact command. Do NOT invent commands.
3. **Check for account context** - If needed, use `--account=SLUG` for multi-account setups
4. **Run the fizzy command** - Use the Bash tool
5. **Parse JSON with jq** - Extract relevant fields to reduce output
6. **Report clearly** - Include entity IDs/numbers so user can reference them

## Common Mistakes

| Wrong | Correct | Why |
|-------|---------|-----|
| `fizzy card get 8` | `fizzy card show 8` | No `get` command exists |
| `fizzy card view 8` | `fizzy card show 8` | No `view` command exists |
| `fizzy board columns 1` | `fizzy column list --board 1` | Columns are a separate resource |
| `fizzy step list --card 8` | `fizzy card show 8` | No `step list`; steps are in card show |
| `fizzy step check 5` | `fizzy step update 5 --card 8 --completed` | No `check` command; use update with flag |

**When unsure:** Run `fizzy <resource> --help` to verify available commands.
