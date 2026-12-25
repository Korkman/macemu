# macemu for macemu-appimage-builder

This fork of [kanjitalk755/macemu](https://github.com/kanjitalk755/macemu) contains the source for the AppImages of [macemu-appimage-builder](https://github.com/Korkman/macemu-appimage-builder).

| Branch | Contents |
|---|---|
| `master` | Copy of upstream. Do not commit here. |
| `appimage` | Upstream with the branches in [branches.txt](branches.txt) merged. Generated, do not commit here. |
| `sync` | This file and the workflow which updates `master` and `appimage`. |
| others | One change each, based on `master`. |

The workflow runs daily, after a push to `sync`, and when started by hand on the Actions page. It only updates `appimage` if the source changed, and tags each version as `appimage-<date>-<commit>`.

## Changing something

- **Change a branch:** commit to it, push it and start the workflow.
- **Add or remove a branch:** edit [branches.txt](branches.txt). Remove branches once upstream has merged them.
- **A branch does not merge:** the workflow fails and names the branch, and `appimage` stays as it was. Merge `master` into the branch or rebase it, resolve the conflict and push it.

To test locally without pushing, check out `sync` and run `DRY_RUN=y ./sync.sh`.

GitHub turns off scheduled workflows in public repositories after 60 days without activity. They can be turned on again on the Actions page.
