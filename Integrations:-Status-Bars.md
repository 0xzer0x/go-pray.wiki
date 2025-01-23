## Status Bars

### Waybar

Dependencies:

- `jq`
- [Nerd Font](https://nerdfonts.com)

Add the following script to `scripts` directory in your [Waybar](https://github.com/Alexays/Waybar/wiki/Configuration#config-file) configuration location:

```bash
#!/usr/bin/env bash
set -euo pipefail

# NOTE: not needed if go-pray is in your $PATH
_GO_PRAY="$HOME/.local/bin/go-pray"

_text="$("${_GO_PRAY}" next)"
_calendar="$("${_GO_PRAY}" calendar)"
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
