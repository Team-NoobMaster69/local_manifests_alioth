# Local Manifests from alioth

## How to use

1. Clone this manifest repository into `.repo/local_manifests`:
   ```bash
   git clone https://github.com/Team-NoobMaster69/local_manifests_alioth.git.git -b yaap-seventeen .repo/local_manifests
   ```

2. Sync the repositories:
   ```bash
   repo sync
   ```

3. Apply all required patches:
   ```bash
   for patch in $(find .repo/local_manifests -name "*.patch" | sort); do git -C "$(dirname "${patch#.repo/local_manifests/}")" am "$PWD/$patch"; done
   ```
   *(Or individually)*:
   ```bash
   git -C frameworks/av am "$PWD"/.repo/local_manifests/frameworks/av/*.patch
   ```
