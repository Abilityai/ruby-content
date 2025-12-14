# Classify Content Command

Classify a single content item using the 3S+2F framework.

## Usage

```
/classify-content
```

## Workflow

1. Prompt for content (text, file path, or content ID)
2. Analyze using content-classifier sub-agent
3. Determine hook type (3S+2F)
4. Assign pillar
5. Calculate platform suitability
6. Score quality
7. Update inventory with classification
8. Report results

## Classification Output

```
Hook Type: free_value (85% confidence)
Pillar: ai_agents (92% confidence)
Platforms: twitter, linkedin, threads
Quality Score: 8/10

Notes: Strong educational angle with clear AI focus.
Good for professional audiences.
```

## Bulk Classification

To classify multiple items:
1. Run /scan-content first
2. New arrivals auto-classified
3. Or specify multiple IDs/paths

## Manual Override

If classification seems wrong:
1. Provide feedback
2. Suggest correct classification
3. System learns from corrections
