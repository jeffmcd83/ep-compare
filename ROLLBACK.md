# ROLLBACK — EP Ablation Catheter Comparison guide

Current known-good live state is tagged **`stable`** (also `stable-2026-10-14`). List tags: `git tag -l`.

```bash
cd /workspace/ep-compare
git checkout stable -- index.html data sw.js manifest.webmanifest favicon.svg   # or v1.0 / v1.0.1 / v1.1
git commit -qam "Rollback to stable" && git push -q
```
(`v1.0`/`v1.0.1` predate offline support; rolling back to them also removes it — browsers that installed the worker keep a cached copy until it updates.)

Verify: open https://ep.cardiocrossreference.com/ (refresh once), check the version/pass label in the header.

---

## 2026-12-07 cross-guide layout (tag v1.2) → previous e5d91bf
```bash
cd /workspace/ep-compare && git pull -q --rebase
git checkout e5d91bf -- build.py index.html sw.js HANDOFF.md ROLLBACK.md && git rm -q xg_shared.html
git commit -qm "Rollback cross-guide layout (back to e5d91bf)" && git push -q origin main
```
(If later data updates landed after v1.2, prefer `git revert <v1.2 commit>` so their data stays.)

---

## 2026-12-07 Privacy wording (tag v1.3) → previous v1.2 (aa03b3d)
```bash
cd /workspace/ep-compare && git pull -q --rebase
git checkout aa03b3d -- index.html sw.js xg_shared.html && git commit -qm "Rollback Privacy wording to v1.2" && git push -q origin main
```
