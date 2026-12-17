# Submit a package to SimpleArch

The catalog is built from [`data/categories/`](../data/categories/), with one `NN-<id>.json` file per category. Open the closest existing category and use its filename and top-level `id` in your submission. For example, a terminal emulator belongs in [`30-terminal.json`](../data/categories/30-terminal.json) (category ID `terminal`), and a compositor belongs in the file with category ID `compositor-wm`. The category is selected by the file, not by a field on the package.

## Fill in the package entry

Copy [`metadata.json`](metadata.json) and replace the illustrative values. It is one [`PackageItem`](../src/types/catalog.ts), ready to insert as an object inside the category's `packages` array without renaming or wrapping its fields.

- **`id`**: Stable package ID; check the existing catalog before choosing one.
- **`name`, `packageName`, `description`**: Display name, exact installable pacman or AUR package name, and a short description.
- **`source`**: `repo` for an official Arch package or `aur` for one in the AUR.
- **`pros`, `cons`, `tags`, `stabilityScore`**: Optional notes, labels, and a stability score from 1 to 10. Only claim testing or compatibility you can support.
- **`websiteUrl` or `githubUrl`**: Link to the upstream project.
- **`hardwareRequirements`**: Optional; use the exact nested field names from the example.
- **`media`**: Optional preview metadata. Use `before_ricing` with `description` and `file`, or `after_ricing` with an array of entries containing `title`, `description`, `file`, and `type` (`image`, `gif`, or `video`). For a direct PR, use URLs or paths that the live selector can load. In a ZIP, include the actual files in [`media/`](media/) for review.
- **`targetConfigPath`**: Optional target path on the installed machine. Putting a file in the ZIP's [`config/`](config/) folder is a way to share a proposal, not a way to configure an install automatically.

## Choose one submission path

### Direct pull request

1. Add the entry to the `packages` array in the chosen `data/categories/NN-<id>.json` file. Don't commit a copy of the submission folder or a ZIP.
2. Run `node scripts/compile-catalog.mjs` and commit the category change and regenerated `src/data/catalog.json`.
3. Run the checks in [CONTRIBUTING.md](../CONTRIBUTING.md). In your PR, name the category, explain why the package belongs there, and link to its upstream source.

### ZIP for maintainers to review

1. Copy this template folder and fill in `metadata.json`. Include relevant media and any optional baseline config.
2. Compress your copy (for example, `zip -r my-package.zip my-package/`).
3. Open a **Feature request** issue, select **New package in an existing category**, name the target category file, and attach the ZIP to **Proposed change**.

The maintainer reviews the entry and supporting files, adds the approved entry to the appropriate category's `packages` array, and regenerates the catalog. Attaching a ZIP does not publish a package or apply any config.
