# Scan Content Command

Discover new content from source folders.

## Usage

```
/scan-content
```

## Workflow

1. Scan configured source directories for new files
2. Identify supported content types (video, image, text)
3. Compare against existing inventory
4. Add new items to new_arrivals.json
5. Trigger classification for new items
6. Update inventory.json
7. Report findings

## Supported Content Types

- **Video**: .mp4, .mov, .avi, .webm
- **Image**: .jpg, .png, .gif, .webp
- **Text**: .md, .txt, .json

## Source Locations

Default scan paths (configurable):
- Generated Content folders
- Repurposed videos
- Image carousels

## Output

New items added to `/home/developer/shared-in/ruby-orchestrator/content/new_arrivals.json`:

```json
{
  "items": [
    {
      "id": "uuid",
      "path": "/path/to/file",
      "type": "video",
      "discovered_at": "ISO timestamp",
      "classified": false
    }
  ],
  "last_scanned": "ISO timestamp"
}
```

## Report

Summary of scan results:
- Total files scanned
- New items found
- Items pending classification
- Any errors encountered
