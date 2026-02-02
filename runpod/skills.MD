# Runpod Start Script Hooks

Runpod uses its own `/start.sh` to start services like SSH, Jupyter Notebook, etc. It provides hooks via `/pre_start.sh` and `/post_start.sh` that are called if they exist.

## Key Points

- **`/start.sh`** — Main Runpod startup script (handles SSH, Jupyter, etc.)
- **`/pre_start.sh`** — Hook called before main startup (if exists)
- **`/post_start.sh`** — Hook called after main startup (if exists)

When overriding the start CMD, use the provided hooks instead of replacing `/start.sh` entirely.

## Pattern: Injecting Custom Scripts

Write your custom logic into `/post_start.sh` (or `/pre_start.sh`), then exec `/start.sh`:

```bash
bash -lc '
cat >/post_start.sh <<'"'"'EOF'"'"'
#!/bin/bash
# Your custom script here
echo "Running custom post-start logic"
EOF

chmod +x /post_start.sh
exec /start.sh
'
```

## Why Use Hooks

- Preserves Runpod's built-in service management (SSH, Jupyter, etc.)
- Ensures proper startup sequence
- Avoids duplicating Runpod's initialization logic

## Synthetic Data Policy

When running jobs on RunPod, synthetic data handling follows strict rules to prevent accidental use of fake data in production runs.

### Full Runs

**Full runs must never use synthetic data unless explicitly requested by the user.**

- If a full run is specified and actual data cannot be downloaded, the job must **fail with a clear error message** rather than silently falling back to synthetic data
- This prevents scenarios where a user believes they ran a full training job but actually trained on synthetic data
- The error should clearly indicate what data failed to download and how to resolve the issue

### When Synthetic Data is Allowed

Synthetic data may only be used when:

1. **Explicitly requested** — User passes a flag like `--use-synthetic-data` or sets `USE_SYNTHETIC_DATA=true`
2. **Debug/test runs** — When running in a designated debug or test mode (not full runs)
3. **Local development** — When explicitly developing locally without access to production data

### Implementation Pattern

```bash
#!/bin/bash
# Example: Proper data handling in RunPod jobs

FULL_RUN="${FULL_RUN:-false}"
USE_SYNTHETIC_DATA="${USE_SYNTHETIC_DATA:-false}"

download_data() {
    # Attempt to download actual data
    # Returns 0 on success, non-zero on failure
}

if ! download_data; then
    if [ "$FULL_RUN" = "true" ] && [ "$USE_SYNTHETIC_DATA" != "true" ]; then
        echo "ERROR: Failed to download actual data for full run." >&2
        echo "Data download failed. Cannot proceed with full run using synthetic data." >&2
        echo "To use synthetic data, explicitly set USE_SYNTHETIC_DATA=true" >&2
        exit 1
    elif [ "$USE_SYNTHETIC_DATA" = "true" ]; then
        echo "WARNING: Using synthetic data as explicitly requested."
        generate_synthetic_data
    else
        echo "WARNING: Using synthetic data for debug/test run."
        generate_synthetic_data
    fi
fi
```

### Key Points

- **Never silently fall back** to synthetic data on full runs
- **Fail loudly** with actionable error messages when data download fails
- **Require explicit opt-in** for synthetic data on production runs
- **Log clearly** when synthetic data is being used for any reason
