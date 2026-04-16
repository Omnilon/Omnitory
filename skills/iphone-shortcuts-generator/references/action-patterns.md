# Action Patterns for Apple Shortcuts

## Reliable building blocks

### Input and normalization
1. `Ask for Input`
2. `If` input is empty
3. `Show Result` with corrective prompt
4. `Stop This Shortcut`

### Network call with retry
1. `URL`
2. `Get Contents of URL`
3. `If` result has error
4. `Wait` (2-5 seconds)
5. `Get Contents of URL` (retry once)
6. `If` still failing -> `Create Note` (log) + `Show Notification`

### Idempotent append to Notes
1. Generate run key from date + primary input
2. `Find Notes` containing run key
3. `If` match count > 0 -> stop
4. Else append formatted content + run key

### Share-sheet transformer
1. Receive `Shortcut Input`
2. Detect type (`If` URL/Text/File)
3. Route to type-specific branch
4. Normalize output to single text block
5. Send to destination app/API

## Common variable naming
- `v_input_raw`
- `v_input_clean`
- `v_run_key`
- `v_api_response`
- `v_error_message`

Use stable variable names so debugging diffs are easy.
