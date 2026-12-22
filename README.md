# Reaper Cosmetics registry

[cosmetics.json](cosmetics.json) assigns wing colors to Minecraft Java player UUIDs. Reaper Cosmetics clients read the complete file from [GitHub](https://raw.githubusercontent.com/valorantradiant0-sketch/Reaper-Cosmetics/main/cosmetics.json) and match players locally. This file is public. Only repository editors can publish changes.

## Update a cosmetic

Edit the file on the main branch. Each entry under `players` uses a hyphenated UUID as its key. Set `wings` to true and use a six-digit RGB hex color. Set it to false or remove the entry to hide those wings. Keep `version` at 1.

| Color | Hex |
| --- | --- |
| Crimson | #FF4264 |
| Teal | #2FD6BC |
| Violet | #A991FF |
| Amber | #FFAC51 |

Only list players who agree to publication. Their UUIDs can be linked to their usernames and remain in Git history after removal. Local settings never upload changes. Only players using Reaper Cosmetics with shared wings enabled can see the published styles. GitHub caching can delay changes.
