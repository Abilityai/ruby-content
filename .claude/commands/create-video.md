# Create Video Command

Generate an AI avatar video from a script.

## Usage

```
/create-video
```

## Workflow

1. Prompt for video script (or provide inline)
2. Validate script length and structure
3. Add to video_queue.json with status "pending"
4. Generate via HeyGen MCP
5. Convert to vertical format via Creatomate
6. Optionally add branded intro
7. Update queue status to "ready"
8. Report output location

## Script Input

Can be provided as:
- Direct text in conversation
- Path to script file

## Options

- **intro_template**: Branded intro to prepend (default: grow_blur)
- **output_format**: vertical (default) or horizontal
- **add_captions**: true (default) or false

## Example

```
Script: "AI agents are changing everything. Here are 3 reasons why you need to pay attention..."

Options:
- Intro: grow_blur
- Format: vertical
- Captions: yes
```

## Output

Video saved to production folder and tracked in:
`/home/developer/shared-in/ruby-orchestrator/production/video_queue.json`

Returns:
- Video path
- Duration
- File size
- Queue entry ID
