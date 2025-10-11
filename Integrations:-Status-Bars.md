### Waybar

![demo.gif](https://github.com/user-attachments/assets/bcbfbdcf-d219-44f7-95b7-1647df7810d5)

Dependencies:

- `jq`
- [Nerd Font](https://nerdfonts.com)

Add the following script to `scripts` directory in your [Waybar](https://github.com/Alexays/Waybar/wiki/Configuration#config-file) configuration location:

```bash
#!/usr/bin/env bash
set -euo pipefail

# WARN: make sure go-pray is in your PATH
_text="$(go-pray next)"
_calendar="$(go-pray calendar)"
_class="$(cut -d' ' -f1 <<<"${_text}")"

jq \
  --null-input \
  --unbuffered \
  --compact-output \
  --arg class "${_class}" \
  --arg text "${_text}" \
  --arg calendar "${_calendar}" \
  '{ "text": "\($text)", "tooltip": "\($calendar)", "class": "\($class)" }'
```

Add and use the following module in your Waybar configuration:

```json
"custom/go-pray": {
"interval": 60,
"return-type": "json",
"exec": "$HOME/.config/waybar/scripts/go-pray",
"format": "󱠧  {}",
}
```
