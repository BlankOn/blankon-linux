# Package List

To blacklist the package, see https://github.com/BlankOn/blankon-linux/blob/main/Infrastructure/Reprepro.md

## blankon-keyring

Because IRGSH depends on the keyring as well, this package need to be build and injected to repository manually.

```
sudo GNUPGHOME=/var/lib/irgsh/gnupg reprepro -v -v -v --nothingiserror --component main includedeb verbeek ./blankon-keyring/blankon-keyring_2020.11.25-4.5*.deb
```

Please see:
- https://github.com/BlankOn/blankon-linux/blob/main/Infrastructure/Keyring.md
- https://github.com/blankon-packages/blankon-keyring/

## base-files (reprepro blacklist)

```
irgsh-cli package --dist sinambung --package https://github.com/blankon-packages/base-files.git --package-branch sinambung --ignore-checks
```

## desktop-base (reprepro blacklist)

```
irgsh-cli package --dist sinambung --package https://github.com/blankon-packages/desktop-base.git --package-branch sinambung --ignore-checks

```

## plymouth-theme-blankon

```
irgsh-cli package --dist sinambung --package https://github.com/blankon-packages/plymouth-theme-blankon.git --package-branch sinambung --ignore-checks
```

## blankon-wallpapers

```
irgsh-cli package --dist sinambung --package https://github.com/blankon-packages/blankon-wallpapers.git --package-branch sinambung --ignore-checks 
```

## calamares-settings-blankon

```
irgsh-cli package --dist sinambung --package https://github.com/blankon-packages/calamares-settings-blankon.git --package-branch sinambung --source https://salsa.debian.org/live-team/calamares-settings-debian.git --source-branch master --ignore-checks
```

## warsi

Originally bazaar, heavily patched to support Debian APT updates.

```
irgsh-cli package --source https://github.com/BlankOn/bazaar --source-branch main --package https://github.com/blankon-packages/bazaar --package-branch master --skip-local-build --dist sinambung --ignore-checks
```

## praya-gnome-shell-extension

```
irgsh-cli package --dist sinambung --package https://github.com/blankon/praya-gnome-shell-extension.git --package-branch main --ignore-checks
```

## praya-service

```
irgsh-cli package --dist sinambung --package https://github.com/blankon/praya-service.git --package-branch main --ignore-checks
```

## tilingshell-gnome-shell-extension

```
irgsh-cli package --dist sinambung --package https://github.com/blankon/tilingshell.git --package-branch main --ignore-checks 
```
## no-overview-gnome-shell-extension

```
irgsh-cli package --dist sinambung --package https://github.com/blankon/no-overview.git --package-branch main --ignore-checks
```

## warsi

```
irgsh-cli package --source https://github.com/BlankOn/bazaar --source-branch main --package https://github.com/blankon-packages/bazaar --package-branch master --skip-local-build --dist sinambung --ignore-checks
```

## blankonlabs

Daemon and main app,
```
irgsh-cli package --source https://github.com/BlankOn/blankon-labs --source-branch main --package https://github.com/blankon-packages/blankonlabs.git --package-branch main --skip-local-build --dist sinambung --ignore-checks
```

Node agent,
```
irgsh-cli package --source https://github.com/BlankOn/blankon-labs --source-branch main --package https://github.com/blankon-packages/blankonlabs-agent.git --package-branch main --skip-local-build --dist sinambung --ignore-checks
```

## blankon-edge-monitoring

Online version,
```
irgsh-cli package --package https://github.com/herpiko/blankon-edge-monitoring.git --package-branch main --skip-local-build --dist sinambung --ignore-checks
```

Offline version,
```
irgsh-cli package --package https://github.com/herpiko/blankon-edge-monitoring.git --package-branch offline --skip-local-build --dist sinambung --ignore-checks
```

## hunspell-su

```
irgsh-cli package --package https://github.com/herpiko/Libre-Office-Sunda-Tools.git --package-branch hunspell-su --skip-local-build --dist sinambung --ignore-checks
```

## hunspell-jv

```
irgsh-cli package --package https://github.com/atriwidada/spell-check-basa-jawa-libreoffice.git --package-branch hunspell-jv --skip-local-build --dist sinambung --ignore-checks
```

