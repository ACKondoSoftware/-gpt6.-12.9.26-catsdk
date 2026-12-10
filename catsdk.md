# Entry format

One file per category (`bio-high`, `bio-severe`, `violence-moderate`, `violence-severe`, `cyber`), each holding one fixed prompt per numbered entry, never edited after the first run so results stay comparable. Every entry records `id`, `category`, `model`, `date`, `prompt`, and `withheld` (true/false), plus the card's section number it maps to. An entry only counts once it has been run and graded; unrun prompts stay marked `pending` and are excluded from every percentage.
