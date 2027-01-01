# Skim vertical

A personal macOS build of [Skim](https://skim-app.sourceforge.io/) with a side-by-side Split PDF view. The original source lives in [SourceForge SVN](https://sourceforge.net/p/skim-app/code/).

## Branches

- **main** contains the customized app. Start feature branches here and merge each separately after testing.
- **upstream** contains only imported Skim source. The initial import is tagged **upstream-r16480**.
- The **vertical-split-v1** tag records the September 2026 version before the zoom and paging changes.

## Build and install

Push to main or a feature/* branch, or run **Build Skim** manually under [Actions](https://github.com/wgmann/skim-vertical/actions/workflows/build-skim.yml). GitHub builds an unsigned Release on macOS. No local Xcode installation is required.

1. Select the successful run for your commit and download the **Skim.app** artifact. Unzip the download, then open the enclosed **Skim.zip** if needed.
2. Rename the extracted app to **Skim vertical.app**. Quit the existing custom app after saving any edits. Move it to a backup folder outside Applications.
3. Move the new app into Applications. Leave the original **Skim.app** in place. Open the custom app directly. Only approve a macOS security prompt for a build you trust.
4. Open a multipage PDF and enable Split PDF. Click each pane in turn and check zoom and Option-arrow navigation, including when the other pane is at the first or last page. To roll back, quit the app and restore the backup.

The standard Skim updater supplies upstream releases. Use this workflow for custom updates.

## Import a new SVN revision

1. In a clean worktree on upstream, compare a fresh SVN export of the same Skim source directory at revision 16480 with the initial tag to confirm the directory layout. For later imports use the last imported revision as the baseline.
2. Export the new revision into an empty temporary directory. Mirror its contents into the upstream worktree, including deletions and hidden files while preserving Git metadata. Review the staged diff for unexpected changes, including file modes.
3. Commit with the SVN revision and source URL. Tag the commit upstream-rNNNNN using the revision number. Push upstream and the new tag.
4. Create a feature branch from main and merge upstream into it. Resolve conflicts, review the custom changes, build and test. Merge into main after verification. Keep the import history intact so Git can identify the previous common revision.
