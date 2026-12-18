# Source recovery 2026-12-18

Encrypted Git bundle. No deployment, database or keys. Copy source.bundle.gpg into a separate recovery directory. Use the separately stored recovery passphrase at the GnuPG prompt. Never put it in Git or a command line.

Encrypted SHA256 13ff411d63ed927e49790057a600c6351a58059b570ba8e80e1b2f6318f8ab90

    gpg --output source.bundle --decrypt source.bundle.gpg

Check plaintext SHA256 adda4a1a13ebbbd045e5a8bce2313402f5d54425ed488c3eb35df85de30c7bcd before importing into a new repository.

    git init --bare restored.git
    git -C restored.git bundle verify ../source.bundle
    git -C restored.git fetch ../source.bundle "refs/dexian/sources/*:refs/dexian/sources/*" "refs/heads/codex/source-main-20261218:refs/heads/codex/source-main-20261218"
    git -C restored.git fsck --full

Baseline 82e5e60f282d325072197ae35d14fb48cef95d86 combines server and admin sources with two uploaded mini programs. WIP ceb22cdccf61ad6e3850b14998f60b2247aa4ade is a filtered work copy, not a release. Compare components before integrating.
