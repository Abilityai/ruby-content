# Daily Routine Command

Daily content scan and inventory update.

## Usage

```
/daily-routine
```

## Workflow

1. **Content Scan**
   - Scan source folders for new content
   - Classify new arrivals
   - Update inventory.json

2. **Video Queue Check**
   - Check pending video generations
   - Update status for completed jobs
   - Retry failed jobs (once)

3. **Strategy Review**
   - Analyze inventory balance
   - Flag critical gaps
   - Update weekly_plan.json if needed

4. **Health Update**
   - Write heartbeat to monitoring
   - Log any errors

5. **Report**
   - Summarize findings
   - List action items

## Output

Brief daily summary:
- New content discovered: X items
- Videos generated: X complete, X pending
- Inventory status: balanced/gaps noted
- Health: healthy/issues

## Timing

Designed to run:
- Automatically via cron at 9am
- Manually as needed
