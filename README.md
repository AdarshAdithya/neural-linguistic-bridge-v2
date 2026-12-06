# Neural-Linguistic-Bridge (v2 scaffold)

Project skeleton for Neural-Linguistic-Bridge. The layout plans for device firmware, signal processing,
an AI model and a user interface. The original repository is
[AdarshAdithya/Neural-Linguistic-Bridge](https://github.com/AdarshAdithya/Neural-Linguistic-Bridge).

**Status: folder structure only.** No source code has been committed yet; each folder holds a
`.gitkeep` placeholder so the layout is visible.

## Planned layout

```
firmware/          code that runs on the device (microcontroller)
firmware/lib/      firmware libraries
src/processing/    signal cleaning and feature extraction on the computer
src/ai/            model training and inference
src/ui/            user interface
data/              datasets (large or private data stays out of git)
docs/              design notes and documentation
tests/             automated tests
```

`.gitignore` already excludes virtual environments, `node_modules/`, build output, local databases
and `.env` files, so secrets and generated files do not get committed.
