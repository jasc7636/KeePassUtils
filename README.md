# KeePass Sync, Merge and Backup

This is the setup process for the [KeePassXC](https://github.com/keepassxreboot/keepassxc)/[KeePassDX](https://github.com/Kunzisoft/KeePassDX) password managers synced with [Syncthing](https://github.com/syncthing/syncthing).
This repository contains scripts to resolve merge conflicts and create backups.

### Setup 

#### Installation
Install the software
```bash
sudo pacman -S --needed keepassxc syncthing restic openssh libsecret libnotify zenity
```

#### Create Password Database
1. Create the directories
```bash
# Shared directory with the password database
mkdir -p ~/sync/keepass
# For scripts
mkdir -p ~/.local/bin
# For database merges
mkdir -p ~/.local/state/keepass
# For backups
mkdir -p ~/backups/keepass

chmod 700 ~/sync/keepass ~/backups/keepass ~/.local/state/keepass
```
2. Open KeePassXC and create a new database at `~/sync/keepass/Passwords.kdbx`.
3. In KeePassXC, under Tools -> Settings -> General turn on automatic save after every database change and automatic reload when modified
4. In KeePassXC, make sure that it doesn't start at login and the Secret Service Integration is off
5. In KeePassXC, under Database -> Database Settings make sure the history is enabled

#### Set up Syncthing
1. Ignore temporary files and enable syncthing
```bash
cat > ~/sync/keepass/.stignore <<'EOF'
(?d)*.kdbx.*
(?d)*.lock
EOF

systemctl --user enable --now syncthing.service
```
2. Open the syncthing web inteface `http://127.0.0.1:8384`
3. Click Add Folder:
    - Folder Label: `KeePass`
    - Folder ID: `keepass`
    - Folder Path: `~/sync/keepass`
    - In the File Versioning tab, choose Staggered File Versioning
4. Connect the other devices and accept the the shared folder on them. I used Syncthing-Fork on Android
5. Open the database from the shared folder on all the devices and check that they are there

#### Set up the Merge
1. Copy `merge/bin` to `~/.local/bin`. Replace the name for the password database file if needed
```bash
cp -r merge/bin/* ~/.local/bin
chmod 700 ~/.local/bin/keepass-{merge,start,conflict-check}
```
2. Turn on the conflict notifications
```bash
mkdir -p ~/.config/systemd/user
cp -r merge/services/* ~/.config/systemd/user

systemctl --user daemon-reload
systemctl --user enable --now keepass-conflict.path
```
3. Replace the start menu entry with the start script
```bash
mkdir -p ~/.local/share/applications
cp /usr/share/applications/org.keepassxc.KeePassXC.desktop ~/.local/share/applications/
sed -i "s|^Exec=.*|Exec=$HOME/.local/bin/keepass-start %f|" ~/.local/share/applications/org.keepassxc.KeePassXC.desktop
```

The merge script uses `keepassxc-cli merge` to merge changes. If both devices change the same entry, the newer change wins and the older one stays in the entries history.

#### Set up Backups
1. Create a SFTP/SSH key with an empty passphrase such that the backup can run automatically
```bash
ssh-keygen -t ed25519 -N "" -C keepass-backup -f ~/.ssh/keepass-backup
```
2. Add the SSH key on the server where the backups are stored on
3. Create a `~/.ssh/config` entry for the backup server
4. Check the connection with
```bash
sftp <ssh-config-host>
```
5. Create a password for backups e.g. randomly
```bash
openssl rand -base64 24
```
Write the password down outside of KeePass.
You need it to restore KeePass when it is lost.
6. Store the password in the keyring of the computer
```bash
secret-tool store --label="KeePass backup password" service keepass-restic
```
7. Copy the backup scripts from `backup/bin` to `~/.local/bin`
```bash
cp -r backup/bin/* ~/.local/bin
chmod 700 ~/.local/bin/keepass-restic ~/.local/bin/keepass-backup
```
8. Create the first backup and check that no errors occured
```bash
~/.local/bin/keepass-restic init
~/.local/bin/keepass-backup
~/.local/bin/keepass-restic snapshots
```
9. Create and start the backup service
```bash
cp -r backup/services/* ~/.config/systemd/user

systemctl --user daemon-reload
systemctl --user enable --now keepass-backup.timer
systemctl --user start keepass-backup.service
systemctl --user list-timers 'keepass-*'
```
Check the date for the next run of `keepass-backup.timer`


### Restoring

#### Restoring a incorrect merge
1. Close the database on all devices
2. Find the conflict via the date
```bash
ls ~/backups/keepass/conflicts
```
3. Backup the current database and replace it with the incorrectly merged conflict
```bash
cp ~/sync/keepass/Passwords.kdbx ~/backups/keepass/wrong-merge.kdbx
cp ~/backups/keepass/conflicts/FOLDER/before-merge.kdbx ~/sync/keepass/Passwords.kdbx
```
4. Open the other Versions (the sync-conflict file or the backed up database) in KeePassXC and copy over the missing entries

#### Restoring the backup
1. Restore the files from the backup
```bash
~/.local/bin/keepass-restic snapshots
~/.local/bin/keepass-restic restore latest --target ~/restore-keepass
```
2. Open the restored file in KeePassXC and check it
3. Close the database on all devices
4. Copy the restored database to `~/sync/keepass`
```bash
cp ~/restore-keepass/Passwords.kdbx ~/sync/keepass/Passwords.kdbx
```
