The [Ghost Writer](https://github.com/MeAndUnique/GhostWriter) extension allows you to define which content is bundled with which module release in a campaign (GM or Player). Normally you could do this by exporting only the records each module needs to have, but there's still one big limitation with that: the reference manual. A campaign can only have one reference manual, which means you would either need to keep two campaigns, possibly duplicating work, or edit the reference manual by hand after exporting

To solve this problem Ghost Writer allows a user to specify whether pages in a reference manual should be exported for Players, GMs, or both, and injects itself into the Fantasy Grounds exporter to make those changes. 

FGE does the same thing; by specifying the 'ghostWriter' property in the configuration file you can tell the exporter to only export player or GM content. This allows module creators to have a single campaign in which to create their content, while still allowing the flexibility of creating distinct player and GM modules.

Use one of the following two options in a configuration file to export with Ghost Writer
```json
"ghostWriter": "gm",
"ghostWriter": "player",
```
