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
