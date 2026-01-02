---
name: fizzy
description: Manages Fizzy boards, cards, steps, comments, and reactions. Use when user asks about boards, cards, tasks, backlog or anything Fizzy. 
---

# fizzy

Manage Fizzy boards, cards, steps, comments and reactions.  Run `fizzy --help` for all flags.  Each sub-command also has a `--help` flag.

## CRITICAL: Use Exact commands

**Do NOT guess commands.** Always use commands from the Command Reference or validated to be available by running `fizzy --help` or `fizzy <resource> --help`

| Wrong | Correct |
|-------|---------|
| `fizzy card get 8` | `fizzy card show 8` |
| `fizzy board get 1` | `fizzy board show 1` |
| `fizzy step get 5` | `fizzy step show 5` |

**Before running any command:** If you're unsure of the exact syntax, check with `fizzy <resource> --help` first.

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

## Output Format

JSON

## Usage Patterns

**Never dump raw output.** Use jq to reduce tokens.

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

# Paragraphs in HTML for Card Descriptions and Comments

When creating a card or comment, if there are multiple paragraphs in the card description or comment then place a `<p><br></p>` between the paragraphs. This will add spacing in the view.

# Card Statuses

Cards can have the following statuses:
- `published` - Active/open cards
- `closed` - Completed cards
- `not_now` - Postponed cards (marked as not ready)

# Instructions

1. **Determine the action** - What does the user want to do? (list, create, update, move, close, etc.)
2. **Use the Command Reference above** - Match the action to the exact command from the reference or `fizzy --help`. Do NOT invent commands.
3. **Check for account context** - If the user wants data from a specific account, use `--account=ID` with the numeric account ID
4. **Run the appropriate fizzy command** using the Bash tool
5. **Parse the JSON output** to present results clearly
6. **Report the outcome** to the user in a readable format - include entity identifiers in output so user can copy if needed

## Common Mistakes to Avoid

- **No `get` command exists** - Use `show` to view a single resource
- **No `view` command exists** - Use `show` to view a single resource  
- **No `fetch` command exists** - Use `show` or `list`
- **No `step list` command exists** - Steps are included in `card show` output
- **No `step check` command exists** - Use `step update ID --completed` or `--not_completed`
- **Columns are a separate resource** - Use `fizzy column list --board ID`, not `fizzy board columns ID`
