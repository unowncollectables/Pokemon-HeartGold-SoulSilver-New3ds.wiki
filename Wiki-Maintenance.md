# Wiki maintenance

The wiki is an export of repository documentation plus player navigation guides. No game build, ROM, save, or additional GitHub token is needed to generate pages locally. Publishing requires existing Git push access to the initialized wiki.

From an up-to-date source checkout:

```sh
git clone https://github.com/unowncollectables/Pokemon-HeartGold-SoulSilver-New3ds.wiki.git ../hgss-wiki
python3 scripts/build_wiki.py ../hgss-wiki
git -C ../hgss-wiki diff --stat
git -C ../hgss-wiki add -- '*.md'
git -C ../hgss-wiki commit -m "Refresh complete project wiki"
git -C ../hgss-wiki push origin HEAD
```

If the wiki clone already exists, pull its current branch before generating. Review the diff before committing. The exporter overwrites its generated pages but does not delete unrecognized pages. Review stale generated pages manually if source documents are removed or renamed. Custom edits to generated pages should go into the source document or exporter first, otherwise the next export replaces them.

Each reference page links to its exact source commit. Relative document links become wiki links; images and other source files link to that pinned revision. Historical archives receive a banner, and older mixed-status references warn readers to use the current player guides.

Before publishing, refresh the player summaries against the newest README, FAQ, handoff, and release notes. Their status statements require editorial review; importing a newer source page does not automatically rewrite the summaries.
