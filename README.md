# YubiKey + GPG Developer Identity Guide

A comprehensive, step-by-step guide for generating a GPG key hierarchy, loading subkeys onto a YubiKey, publishing your identity, and performing recurring maintenance — all from an air-gapped Debian live USB.

**Last updated:** May 2026
**Intended audience:** Developers setting up a long-term cryptographic identity for signing commits, packages, and software releases.

---

## Table of Contents

1. [Concepts and Architecture](#1-concepts-and-architecture)
2. [Prerequisites](#2-prerequisites)
3. [Phase 1 — Prepare the Air-Gapped Environment](#3-phase-1--prepare-the-air-gapped-environment)
4. [Phase 2 — Generate the Master Key](#4-phase-2--generate-the-master-key)
5. [Phase 3 — Create Subkeys](#5-phase-3--create-subkeys)
6. [Phase 4 — Back Up Everything](#6-phase-4--back-up-everything)
7. [Phase 5 — Configure the YubiKey PINs](#7-phase-5--configure-the-yubikey-pins)
8. [Phase 6 — Load Subkeys onto the YubiKey](#8-phase-6--load-subkeys-onto-the-yubikey)
9. [Phase 7 — Export and Transfer the Public Key](#9-phase-7--export-and-transfer-the-public-key)
10. [Phase 8 — Set Up Your Daily Machine](#10-phase-8--set-up-your-daily-machine)
11. [Phase 9 — Publish Your Public Key](#11-phase-9--publish-your-public-key)
12. [Phase 10 — Configure Git Signing](#12-phase-10--configure-git-signing)
13. [Phase 11 — Verify Everything Works](#13-phase-11--verify-everything-works)
14. [Recurring: Extend Subkey Expiration](#14-recurring-extend-subkey-expiration)
15. [Recurring: Rotate a Subkey](#15-recurring-rotate-a-subkey)
16. [Recurring: Add a New UID (Email Address)](#16-recurring-add-a-new-uid-email-address)
17. [Recurring: Revoke a UID](#17-recurring-revoke-a-uid)
18. [Emergency: Revoke a Subkey](#18-emergency-revoke-a-subkey)
19. [Emergency: Revoke the Entire Key](#19-emergency-revoke-the-entire-key)
20. [Optional: SSH via GPG Agent](#20-optional-ssh-via-gpg-agent)
21. [Optional: FIDO2 / WebAuthn Setup](#21-optional-fido2--webauthn-setup)
22. [Quick Reference Card](#22-quick-reference-card)
23. [Glossary](#23-glossary)
24. [Further Reading](#24-further-reading)

---

## 1. Concepts and Architecture

Before touching any commands, it helps to understand what you're building.

### The Key Hierarchy

A GPG "key" is not a single cryptographic key. It is a **certificate** — a structured bundle containing multiple keypairs, identity information, and signatures binding them together.

```
Master Key (Certify only) ← Your long-term identity anchor
├── Signing Subkey        ← Signs commits, tags, packages
├── Encryption Subkey     ← Decrypts messages sent to you
├── Authentication Subkey ← SSH authentication
├── UID: "Your Name <you@example.com>"
└── Self-signatures binding everything together
```

**Master key:** Its only job is to certify (bind) subkeys and UIDs to your identity. It should never be used for day-to-day operations. It lives offline on your backup media.

**Subkeys:** These are independent keypairs, not derived from the master key. They are signed by the master key to establish a chain of trust. The subkeys live on your YubiKey.

**UIDs:** Metadata (name + email) attached to the master key via a self-signature. They declare your identity. You can have multiple UIDs and revoke them individually.

### Why This Structure Matters

If your YubiKey is lost or compromised, you revoke the affected subkeys and generate new ones from the master key. Your identity (the master key) survives. Anyone who trusts your master key will automatically trust the new subkeys.

If you used a single key for everything and lost it, your entire identity would be gone.

### What Lives Where

| Component | Location | Why |
|---|---|---|
| Master private key | Encrypted backup media (USB + microSD), used only on air-gapped machine | Maximum protection — this is your identity |
| Master private key (optional) | GPG keyring on encrypted air-gapped USB | Convenience — avoids import/export each session (see Phase 4 note) |
| Subkey private keys | YubiKey hardware token | Used daily but never extractable from hardware |
| Full public certificate | Keyservers, Git forges, your daily machine | Anyone can have this — it's public |
| Revocation certificate | Backup media alongside master key | Emergency use only |

> **Reference:** The GNU Privacy Handbook provides foundational reading on key management:
> https://www.gnupg.org/gph/en/manual.html

---

## 2. Prerequisites

### Hardware

- **YubiKey 5 series** (or newer). Firmware 5.2.3+ is required for Ed25519 keys. Check with `ykman info` on a networked machine beforehand.
- **USB flash drive** — for master key backup.
- **microSD card** (with adapter) — second, geographically separate backup.
- **USB flash drive for Debian** — your air-gapped OS install.

### Software (to be installed on the Debian live USB)

- `gnupg` (version 2.2+)
- `scdaemon` (smartcard daemon for GPG)
- `pcscd` (PC/SC daemon for smartcard readers)
- `yubikey-manager` (`ykman` CLI)
- `hopenpgp-tools` (optional, for key auditing with `hokey`)
- `paperkey` (optional, for paper backup of key material)
- `secure-delete` (optional, for `srm` secure file removal)
- `kleopatra` (optional, GUI certificate manager — requires desktop environment)
- `yubikey-manager-qt` (optional, GUI for YubiKey configuration — requires desktop environment)

### Information You'll Need

- **Full name** — as you want it on your public identity (permanent).
- **Email address** — must match accounts where you'll register the key (e.g., your Protonmail address). You can add more emails later.
- **Passphrase** — a strong passphrase for the master key. Use a long, memorable phrase (5+ random words from a diceware list is ideal). This protects your offline backups.

---

## 3. Phase 1 — Prepare the Air-Gapped Environment

### Install Debian to a USB Drive

On a networked machine, download the Debian stable netinst or full DVD ISO and verify its signature:

```bash
# Download the ISO and its signature
wget https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-12.x.x-amd64-netinst.iso
wget https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/SHA256SUMS
wget https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/SHA256SUMS.sign

# Verify
gpg --verify SHA256SUMS.sign SHA256SUMS
sha256sum -c SHA256SUMS --ignore-missing
```

Flash the ISO to a temporary boot medium and install Debian to your designated USB drive, selecting it as the target disk.

**Choose your install type:**

- **Minimal (terminal only):** Select no desktop environment during the Debian installer. This is the lightest option — all GPG and YubiKey operations work entirely from the command line.
- **Lightweight desktop (recommended):** Select XFCE or LXQt during install. This gives you a file manager for navigating backup media, a web browser or markdown viewer for reading this guide, and the option to run GUI tools for key and YubiKey management. The overhead is minimal for a machine that only boots a few times a year.

A full GNOME or KDE desktop is unnecessary here — XFCE or LXQt provides everything you need without the bloat.

**Encryption (recommended):** During the Debian installer, choose "Guided — use entire disk and set up encrypted LVM" when partitioning the USB drive. Use a strong passphrase. This protects the contents of the USB if it's lost or stolen — particularly important if you choose to keep a working copy of the master key on this machine (see [A Note on Keeping Keys on the Air-Gapped USB](#a-note-on-keeping-keys-on-the-air-gapped-usb) in Phase 4).

### Install Required Packages (While Still Online)

Boot into your new Debian USB install and run:

```bash
sudo apt update
sudo apt install -y \
  gnupg \
  scdaemon \
  pcscd \
  yubikey-manager \
  hopenpgp-tools \
  paperkey \
  secure-delete
```

**Optional GUI tools** (if you installed a desktop environment):

```bash
sudo apt install -y \
  kleopatra \
  yubikey-manager-qt
```

Kleopatra (KDE's certificate manager) provides a visual interface for inspecting key details, trust levels, and subkey status. YubiKey Manager Qt (`ykman-gui`) gives a graphical view of your YubiKey's configuration, firmware, and slot status. Both are useful for at-a-glance confirmation of key and card state, though you'll still use the terminal for the core operations (keytocard, expire, adduid) since the GUIs don't expose everything.

Verify installations:

```bash
gpg --version          # Should be 2.2+
ykman --version        # Should respond with a version number
systemctl status pcscd # Should be active
```

### Disconnect from the Internet — Permanently

```bash
# Identify your network interface
ip link show

# Disable it
sudo ip link set <interface> down

# Optionally remove the driver to be thorough
sudo modprobe -r <wifi_module>   # e.g., iwlwifi

# Verify — should show no active connections
ip addr
ping -c1 1.1.1.1   # Should fail
```

**From this point forward, this machine must never connect to a network.** All file transfers happen via USB/microSD.

> **Reference:** For an alternative using Tails with persistent storage, see:
> https://tails.net/doc/persistent_storage/index.en.html

---

## 4. Phase 2 — Generate the Master Key

We generate a master key with **Certify-only** capability. This means it can only sign (certify) subkeys and UIDs — it cannot be used for encryption, signing data, or authentication.

### Configure GPG for Stronger Defaults

Create or edit `~/.gnupg/gpg.conf`:

```bash
mkdir -p ~/.gnupg
chmod 700 ~/.gnupg

cat > ~/.gnupg/gpg.conf << 'EOF'
# Use strong digest algorithms
personal-digest-preferences SHA512 SHA384 SHA256
default-preference-list SHA512 SHA384 SHA256 AES256 AES192 AES ZLIB BZIP2 ZIP Uncompressed
cert-digest-algo SHA512
s2k-digest-algo SHA512
s2k-cipher-algo AES256

# Display preferences
keyid-format 0xlong
with-fingerprint
list-options show-uid-validity
verify-options show-uid-validity

# No comments or version in output
no-comments
no-emit-version
EOF
```

### Decide on Key Algorithm

**If your YubiKey supports Ed25519 (firmware 5.2.3+):**

Ed25519 is recommended — keys are smaller, signatures are faster, and the cryptography is modern. This guide will use Ed25519. Adjust if your YubiKey requires RSA.

**If your YubiKey only supports RSA:**

Use RSA 4096 throughout. Substitute `--quick-generate-key "Your Name <you@email.com>" rsa4096 cert 0` in the commands below.

### Generate the Certify-Only Master Key

```bash
# Generate master key — Certify only, no expiration (0 = never)
gpg --quick-generate-key "Your Name <you@protonmail.com>" ed25519 cert 0
```

GPG will prompt you for a passphrase. **Use the strong passphrase you prepared.** This protects the master key on your backup media.

Note the key fingerprint and long key ID in the output. Record them:

```bash
# List your new key
gpg --list-keys --keyid-format 0xlong

# Example output:
# pub   ed25519/0xABCDEF1234567890 2026-05-25 [C]
#       Key fingerprint = AAAA BBBB CCCC DDDD EEEE  FFFF ABCD EF12 3456 7890
# uid                   [ultimate] Your Name <you@protonmail.com>
```

Write down or save the full 40-character fingerprint. You will reference it throughout this guide as `<FINGERPRINT>` and the long key ID as `<KEY_ID>`.

> **Reference:** GnuPG key generation documentation:
> https://www.gnupg.org/documentation/manuals/gnupg/OpenPGP-Key-Management.html

---

## 5. Phase 3 — Create Subkeys

Now add three subkeys to the master key — each with a dedicated purpose. We give them a 2-year expiration, which you can extend later (see [Recurring: Extend Subkey Expiration](#14-recurring-extend-subkey-expiration)).

```bash
# Signing subkey — for commits, tags, packages
gpg --quick-add-key <FINGERPRINT> ed25519 sign 2y

# Encryption subkey — for receiving encrypted messages
gpg --quick-add-key <FINGERPRINT> cv25519 encr 2y

# Authentication subkey — for SSH
gpg --quick-add-key <FINGERPRINT> ed25519 auth 2y
```

Verify the full key structure:

```bash
gpg --list-keys --keyid-format 0xlong <FINGERPRINT>

# Expected output should show:
# pub   ed25519/0x...  [C]          ← Master (Certify)
# sub   ed25519/0x...  [S]          ← Signing
# sub   cv25519/0x...  [E]          ← Encryption
# sub   ed25519/0x...  [A]          ← Authentication
```

Note the key ID of the **Signing subkey** (the `[S]` one) — you'll need it for Git configuration later. We'll refer to it as `<SIGNING_SUBKEY_ID>`.

> **Reference:** Subkey management in GnuPG:
> https://wiki.debian.org/Subkeys

---

## 6. Phase 4 — Back Up Everything

**This is the most important phase.** Once you move subkeys to the YubiKey, the local copies are deleted. These backups are your only recovery path.

### Mount Your Backup Media

```bash
# Plug in your USB and microSD
lsblk   # Identify the device names, e.g., /dev/sdb1, /dev/sdc1

sudo mkdir -p /mnt/usb /mnt/microsd
sudo mount /dev/sdb1 /mnt/usb
sudo mount /dev/sdc1 /mnt/microsd
```

### Export Everything

```bash
# Create a working directory for exports
mkdir -p ~/key-export

# 1. Master secret key (includes subkeys)
gpg --armor --export-secret-keys <FINGERPRINT> > ~/key-export/master-secret-key.asc

# 2. Subkeys only (useful for restoring to a new machine without the master)
gpg --armor --export-secret-subkeys <FINGERPRINT> > ~/key-export/subkeys-secret.asc

# 3. Public key (the full certificate you'll publish)
gpg --armor --export <FINGERPRINT> > ~/key-export/public-key.asc

# 4. Revocation certificate (auto-generated during key creation)
cp ~/.gnupg/openpgp-revocs.d/<FINGERPRINT>.rev ~/key-export/revocation-cert.rev

# 5. Trust database
gpg --export-ownertrust > ~/key-export/ownertrust.txt
```

### Copy to Both Backup Media

```bash
cp -r ~/key-export/* /mnt/usb/
cp -r ~/key-export/* /mnt/microsd/
```

### Verify Backups Are Readable

This step is critical. Test that the backups can actually be imported.

```bash
# Create a temporary GPG home directory
export GNUPGHOME=$(mktemp -d)

# Import from the USB backup
gpg --import /mnt/usb/master-secret-key.asc

# List keys in the temporary keyring — should show your full key
gpg --list-secret-keys

# Clean up the temporary keyring
rm -rf "$GNUPGHOME"
unset GNUPGHOME
```

Repeat for the microSD if you want to be thorough.

### Unmount and Secure the Media

```bash
sudo umount /mnt/usb
sudo umount /mnt/microsd
```

Store the USB and microSD in two separate, secure, physical locations (e.g., one at home, one in a safe deposit box or at a trusted family member's house). They contain your entire cryptographic identity.

### Clean Up the Export Directory

```bash
# Securely delete the export staging directory
srm -r ~/key-export
# Or if srm is not available:
rm -rf ~/key-export
```

### A Note on Keeping Keys on the Air-Gapped USB

At this point, the master private key still exists in the GPG keyring on this air-gapped machine (`~/.gnupg/`). You have two options:

**Option A — Delete it (purist approach):** Wipe the local keyring so the master key exists only on your backup media. This minimizes the number of places the key lives. Each time you need to perform a maintenance operation (extending expiration, adding UIDs, etc.), you'll import the master key from backup, do the work, export the updated key, and delete the local copy again.

```bash
# Delete the entire local keyring
rm -rf ~/.gnupg
# Recreate it fresh for next session
mkdir -p ~/.gnupg && chmod 700 ~/.gnupg
```

**Option B — Keep it (convenience approach):** Leave the master key in the local keyring on the encrypted air-gapped USB. Since the full-disk encryption protects the contents at rest, an attacker would need both physical possession of the USB and your encryption passphrase. This means the next time you boot this machine for a maintenance operation, the key is simply there — no import step needed.

If you choose Option B, treat this as a **working copy, not a backup.** Still maintain the two separate offline backups (USB + microSD in different physical locations) as your authoritative recovery path. If the air-gapped USB fails, gets corrupted, or the install breaks, you haven't lost anything because your real backups are elsewhere.

Either option is reasonable. Option A is stricter; Option B is more practical for most developers. The important thing is that your two dedicated backups exist regardless.

> **Reference:** Paperkey can produce a printable plain-text version of your secret key as an additional backup medium:
> https://www.jabberwocky.com/software/paperkey/

---

## 7. Phase 5 — Configure the YubiKey PINs

The YubiKey ships with default PINs. **Change them immediately.**

```bash
gpg --card-edit

gpg/card> admin              # Enable admin commands
gpg/card> passwd
```

You'll be prompted to change three things:

1. **PIN** (default: `123456`) — required for daily signing/decryption. Choose a 6–8 digit PIN you'll remember. You enter this every time you use the YubiKey (or once per session, depending on your touch policy).

2. **Admin PIN** (default: `12345678`) — required for administrative operations (loading keys, changing settings). Use an 8+ digit PIN. You'll need this rarely.

3. **Reset Code** (optional) — can reset a locked PIN without the Admin PIN. Set one if you want an extra recovery path.

```
gpg/card> quit
```

### Set Touch Policy (Optional but Recommended)

Require a physical touch of the YubiKey for each operation. This prevents malware from silently using the key.

```bash
# Require touch for signing
ykman openpgp keys set-touch sig on

# Require touch for encryption
ykman openpgp keys set-touch enc on

# Require touch for authentication
ykman openpgp keys set-touch aut on
```

Options are `on` (always require touch), `off`, `fixed` (on, but cannot be changed later without a full reset), and `cached` (touch once, then cache for 15 seconds).

> **Reference:** YubiKey Manager CLI documentation:
> https://docs.yubico.com/software/yubikey/tools/ykman/OpenPGP_Commands.html

---

## 8. Phase 6 — Load Subkeys onto the YubiKey

This is a **destructive** operation. GPG moves the private subkey material to the YubiKey and replaces the local copies with stubs. That's why we backed up first.

### Plug In Your YubiKey

```bash
# Verify the YubiKey is detected
gpg --card-status
```

You should see card information including the manufacturer and serial number. If this fails, ensure `pcscd` is running:

```bash
sudo systemctl start pcscd
```

### Move Subkeys to Card Slots

```bash
gpg --edit-key <FINGERPRINT>
```

You are now in the GPG interactive prompt. You'll select each subkey individually and move it to the appropriate card slot.

**Move the Signing subkey:**

```
gpg> key 1                   # Selects the first subkey (Signing [S])
                              # An asterisk (*) appears next to it
gpg> keytocard
Please select where to store the key:
   (1) Signature key
Your selection? 1
gpg> key 1                   # Deselect it (toggle off the asterisk)
```

**Move the Encryption subkey:**

```
gpg> key 2                   # Selects the second subkey (Encryption [E])
gpg> keytocard
Please select where to store the key:
   (2) Encryption key
Your selection? 2
gpg> key 2                   # Deselect
```

**Move the Authentication subkey:**

```
gpg> key 3                   # Selects the third subkey (Authentication [A])
gpg> keytocard
Please select where to store the key:
   (3) Authentication key
Your selection? 3
gpg> key 3                   # Deselect
```

**Save and exit:**

```
gpg> save
```

### Verify the Subkeys Are on the Card

```bash
gpg --card-status
```

You should see all three subkeys listed under the card's key slots (Signature key, Encryption key, Authentication key) with their creation dates and key IDs.

Also verify that local copies are now stubs:

```bash
gpg --list-secret-keys --keyid-format 0xlong

# Subkeys should show "ssb>" — the ">" indicates
# the private key is a stub pointing to the card
```

> **Reference:** YubiKey guide by drduh (the canonical community reference):
> https://github.com/drduh/YubiKey-Guide


---

## 9. Phase 7 — Export and Transfer the Public Key

You need to get your public key off the air-gapped machine and onto your daily driver. Use one of your backup media (or a separate USB) as a transfer medium.

```bash
# Mount a transfer USB
sudo mount /dev/sdb1 /mnt/usb

# Export the public key
gpg --armor --export <FINGERPRINT> > /mnt/usb/public-key.asc

# Unmount
sudo umount /mnt/usb
```

You can now shut down the air-gapped Debian machine. You're done with it until you need to perform a recurring maintenance operation.

---

## 10. Phase 8 — Set Up Your Daily Machine

On your regular development machine (connected to the internet):

### Install GPG and Smartcard Tools

```bash
# Debian/Ubuntu
sudo apt install gnupg scdaemon pcscd yubikey-manager

# Arch
sudo pacman -S gnupg ccid pcsclite yubikey-manager

# Void
sudo xbps-install gnupg gnupg2-scdaemon pcsclite pcsc-ccid yubikey-manager

# openSUSE
sudo zypper install gpg2 pcsc-ccid yubikey-manager
```

### Import Your Public Key

```bash
# From the transfer USB
gpg --import /path/to/public-key.asc
```

### Set Trust Level

Since this is your own key, mark it as ultimately trusted:

```bash
gpg --edit-key <FINGERPRINT>
gpg> trust
Your decision? 5             # Ultimate trust
Do you really want to set this key to ultimate trust? (y/N) y
gpg> quit
```

### Verify the YubiKey Is Detected

Plug in your YubiKey:

```bash
gpg --card-status
```

The subkeys should appear, and GPG should show the card serial number. Now any operation that requires a private subkey (signing, decryption, authentication) will automatically reach for the YubiKey.

### Apply the Same `gpg.conf` Preferences

Copy the `gpg.conf` from [Phase 2](#4-phase-2--generate-the-master-key) to `~/.gnupg/gpg.conf` on your daily machine for consistent behavior.

---

## 11. Phase 9 — Publish Your Public Key

### keys.openpgp.org (Recommended Primary)

```bash
gpg --keyserver hkps://keys.openpgp.org --send-keys <FINGERPRINT>
```

After uploading, **you must verify your email**. Visit https://keys.openpgp.org/upload and paste your public key (or upload the `.asc` file). The server will send a verification link to each email in your UIDs. Click it. Until you verify, your key is published without UID information (the email is stripped for privacy).

### Ubuntu Keyserver (Optional, Later)

```bash
gpg --keyserver hkps://keyserver.ubuntu.com --send-keys <FINGERPRINT>
```

Ubuntu's keyserver does not require email verification. You can publish here at any time. Note that it operates independently from keys.openpgp.org — they do not synchronize.

### Git Forges

**Self-hosted GitLab:**
Go to your profile → User Settings → GPG Keys. Paste the output of:

```bash
gpg --armor --export <FINGERPRINT>
```

The email in your GPG UID must exactly match a verified email on your GitLab account.

**GitHub:**
Settings → SSH and GPG keys → New GPG key. Paste the same public key block.

> **Reference:** keys.openpgp.org documentation and policy:
> https://keys.openpgp.org/about

---

## 12. Phase 10 — Configure Git Signing

```bash
# Tell Git which key to sign with
# Use the Signing subkey ID (the [S] one), suffixed with !
# The ! forces Git to use this specific subkey rather than letting GPG choose
git config --global user.signingkey <SIGNING_SUBKEY_ID>!

# Sign all commits automatically
git config --global commit.gpgsign true

# Sign all tags automatically
git config --global tag.gpgsign true

# Use the correct GPG binary (usually gpg2 on some systems)
git config --global gpg.program gpg
```

### Verify Git Config

```bash
git config --global --list | grep -E 'signingkey|gpgsign|gpg'
```

> **Reference:** Git documentation on signing:
> https://git-scm.com/book/en/v2/Git-Tools-Signing-Your-Work

---

## 13. Phase 11 — Verify Everything Works

### Test a Signed Commit

```bash
mkdir /tmp/gpg-test && cd /tmp/gpg-test
git init
git commit --allow-empty -m "Test signed commit"
```

GPG should prompt you for your YubiKey PIN (and a physical touch if you set touch policy). If this succeeds:

```bash
git log --show-signature -1
```

You should see "Good signature from Your Name <you@protonmail.com>".

### Test with the YubiKey Unplugged

Remove the YubiKey and try another commit:

```bash
git commit --allow-empty -m "Should fail"
```

This should fail with an error about the secret key being unavailable. This confirms the private key material is not on your local disk.

### Push to GitLab and Verify the Badge

Push a signed commit to your self-hosted GitLab. Navigate to the commit in the web UI — you should see a green "Verified" badge.

### Clean Up

```bash
rm -rf /tmp/gpg-test
```

---

## 14. Recurring: Extend Subkey Expiration

**When:** A few weeks before your subkeys expire (set a calendar reminder).

**Where:** On the air-gapped Debian USB.

### Step 1 — Boot the Air-Gapped Machine and Access the Master Key

**If you kept the master key in the local keyring (Option B from Phase 4):** Simply boot the air-gapped machine and unlock the encrypted disk. The master key is already available — skip to Step 2.

**If you wiped the local keyring (Option A from Phase 4):**

```bash
# Mount backup media
sudo mount /dev/sdb1 /mnt/usb

# Import the master secret key into this session's keyring
gpg --import /mnt/usb/master-secret-key.asc
```

### Step 2 — Extend Each Subkey

```bash
gpg --edit-key <FINGERPRINT>

# For each subkey:
gpg> key 1           # Select first subkey
gpg> expire
Key is valid for? (0) 2y
gpg> key 1           # Deselect

gpg> key 2           # Select second subkey
gpg> expire
Key is valid for? (0) 2y
gpg> key 2           # Deselect

gpg> key 3           # Select third subkey
gpg> expire
Key is valid for? (0) 2y
gpg> key 3           # Deselect

gpg> save
```

### Step 3 — Export the Updated Public Key

```bash
# Mount a transfer/backup USB if not already mounted
sudo mount /dev/sdb1 /mnt/usb

gpg --armor --export <FINGERPRINT> > /mnt/usb/public-key-updated.asc
```

### Step 4 — Update Your Backups

Re-export the master secret key as well (the binding signatures have changed):

```bash
gpg --armor --export-secret-keys <FINGERPRINT> > /mnt/usb/master-secret-key.asc
```

Copy to your microSD backup as well. Even if you're keeping a working copy in the local keyring (Option B), always keep the dedicated backups in sync.

### Step 5 — Transfer and Publish

On your daily machine:

```bash
# Import the updated public key
gpg --import /path/to/public-key-updated.asc

# Re-publish to keyservers
gpg --keyserver hkps://keys.openpgp.org --send-keys <FINGERPRINT>
gpg --keyserver hkps://keyserver.ubuntu.com --send-keys <FINGERPRINT>

# Re-upload to GitLab / GitHub (paste the updated public key)
gpg --armor --export <FINGERPRINT>
```

The keyserver merges the new expiration signatures into the existing entry. Anyone who refreshes your key gets the updated expiration.

---

## 15. Recurring: Rotate a Subkey

**When:** You suspect compromise of a subkey, want to move to a different algorithm, or just want to practice good hygiene. This is less common than extending expiration.

### On the Air-Gapped Machine

Access the master key (boot and unlock if using Option B, or import from backup if using Option A):

```bash
# Option A only — import from backup first:
gpg --import /mnt/usb/master-secret-key.asc

# Then proceed (both options):
gpg --edit-key <FINGERPRINT>

# Revoke the old subkey
gpg> key 1            # Select the subkey to revoke
gpg> revkey
gpg> key 1            # Deselect

# Add a new subkey
gpg> addkey
# Follow prompts: select algorithm, capability, and expiration

gpg> save
```

### Move the New Subkey to the YubiKey

```bash
gpg --edit-key <FINGERPRINT>
gpg> key <N>          # Select the new subkey (check numbering)
gpg> keytocard
# Select the appropriate slot
gpg> save
```

Then export, transfer, and publish the updated public key as in the renewal process.

### Update Git Config

If you rotated the Signing subkey, update your Git signing key:

```bash
git config --global user.signingkey <NEW_SIGNING_SUBKEY_ID>!
```

---

## 16. Recurring: Add a New UID (Email Address)

**When:** You get a new email address (e.g., a work email) and want it associated with your key.

### On the Air-Gapped Machine

Access the master key (boot and unlock if using Option B, or import from backup if using Option A):

```bash
# Option A only — import from backup first:
gpg --import /mnt/usb/master-secret-key.asc

# Then proceed (both options):
gpg --edit-key <FINGERPRINT>

gpg> adduid
Real name: Your Name
Email address: newemail@work.com
Comment:                          # Usually leave blank
gpg> save
```

### Set UID Priority (Optional)

If you want to change which UID is primary:

```bash
gpg --edit-key <FINGERPRINT>
gpg> uid 2            # Select the UID you want as primary
gpg> primary
gpg> save
```

Export, transfer, and publish as usual. On keys.openpgp.org, you'll need to re-verify the new email address.

---

## 17. Recurring: Revoke a UID

**When:** You leave a job and want to disassociate that email from your key.

### On the Air-Gapped Machine

Access the master key (boot and unlock if using Option B, or import from backup if using Option A):

```bash
# Option A only — import from backup first:
gpg --import /mnt/usb/master-secret-key.asc

# Then proceed (both options):
gpg --edit-key <FINGERPRINT>

gpg> uid 2            # Select the UID to revoke
gpg> revuid
Really revoke this user ID? (y/N) y
gpg> save
```

Export, transfer, and publish. The revocation signature is merged into the public key on keyservers. Note that anyone who already has a copy of your key with that UID will still see it — revocation signals it's no longer valid, but doesn't erase history.

---

## 18. Emergency: Revoke a Subkey

**When:** Your YubiKey is lost, stolen, or you believe a subkey is compromised.

Follow the steps in [Recurring: Rotate a Subkey](#15-recurring-rotate-a-subkey), focusing on the `revkey` step. The urgency difference is that you should publish the revocation as quickly as possible.

### If You Don't Have Immediate Access to the Air-Gapped Machine

This is a problem. You cannot revoke subkeys without the master private key. This is why having two backup copies in two locations is important — get to one as soon as you can.

In the meantime, notify any services that rely on your key (GitLab, GitHub, colleagues) that the key may be compromised.

---

## 19. Emergency: Revoke the Entire Key

**When:** Your master key backup media is compromised, or you've lost access to it entirely and want to prevent future misuse.

### If You Have the Pre-Generated Revocation Certificate

```bash
gpg --import /mnt/usb/revocation-cert.rev
```

This immediately marks your key as revoked. Then publish:

```bash
gpg --keyserver hkps://keys.openpgp.org --send-keys <FINGERPRINT>
gpg --keyserver hkps://keyserver.ubuntu.com --send-keys <FINGERPRINT>
```

Remove the key from GitLab, GitHub, and any other services.

### If You've Lost Everything

You cannot revoke a key without either the master private key or the pre-generated revocation certificate. This is the worst-case scenario and is why we create backups in two locations and generate the revocation certificate at key creation time.

All you can do is remove the key from services you control and inform people who have it that it should no longer be trusted.

---

## 20. Optional: SSH via GPG Agent

Your Authentication subkey on the YubiKey can double as an SSH key, eliminating the need for separate SSH key management.

### Enable SSH Support in GPG Agent

Add to `~/.gnupg/gpg-agent.conf`:

```bash
cat >> ~/.gnupg/gpg-agent.conf << 'EOF'
enable-ssh-support
EOF
```

### Set the Environment Variables

Add to your shell profile (`~/.bashrc`, `~/.zshrc`, etc.):

```bash
export GPG_TTY=$(tty)
export SSH_AUTH_SOCK=$(gpgconf --list-dirs agent-ssh-socket)
gpgconf --launch gpg-agent
```

### Restart the Agent

```bash
gpgconf --kill gpg-agent
gpgconf --launch gpg-agent
```

### Get Your SSH Public Key

```bash
gpg --export-ssh-key <FINGERPRINT>
```

Copy this output to `~/.ssh/authorized_keys` on remote servers, or add it to GitLab/GitHub as an SSH key.

### Test

```bash
ssh-add -L    # Should show your GPG authentication key
ssh user@server  # Should prompt for YubiKey PIN / touch
```

> **Reference:** GnuPG agent SSH support:
> https://wiki.archlinux.org/title/GnuPG#SSH_agent

---

## 21. Optional: FIDO2 / WebAuthn Setup

Separate from GPG, your YubiKey supports FIDO2/WebAuthn for second-factor and passwordless authentication. This is highly recommended for protecting your accounts against phishing and account takeover.

### Set a FIDO2 PIN

```bash
ykman fido access change-pin
```

### Register with Services

Go to the security settings of each service and register the YubiKey as a security key:

- **GitLab** (self-hosted): Profile → Account → Two-Factor Authentication → Register WebAuthn Device
- **GitHub**: Settings → Password and Authentication → Security Keys
- **Protonmail**: Settings → Security → Two-Factor Authentication → Register Security Key
- **PyPI, npm, Docker Hub**: Check each service's 2FA settings

Each service will prompt you to insert and touch the YubiKey during registration.

> **Reference:** Yubico FIDO2 documentation:
> https://docs.yubico.com/yesdk/users-manual/application-fido2/

---

## 22. Quick Reference Card

Copy this section to a separate file for quick access during operations.

### Everyday Commands (Daily Machine)

```bash
# Check card status
gpg --card-status

# List your keys
gpg --list-keys --keyid-format 0xlong
gpg --list-secret-keys --keyid-format 0xlong

# Sign a file
gpg --sign file.tar.gz                      # Produces file.tar.gz.gpg
gpg --detach-sign --armor file.tar.gz       # Produces file.tar.gz.asc

# Verify a signature
gpg --verify file.tar.gz.asc file.tar.gz

# Encrypt to yourself
gpg --encrypt --recipient <FINGERPRINT> file.txt

# Decrypt
gpg --decrypt file.txt.gpg

# Refresh keys from keyserver (get updated expirations, revocations)
gpg --keyserver hkps://keys.openpgp.org --refresh-keys
```

### Maintenance Commands (Air-Gapped Machine)

```bash
# Option A only — import master key from backup
gpg --import /mnt/usb/master-secret-key.asc
# Option B — just boot and unlock; key is already in the keyring

# Extend subkey expiration
gpg --edit-key <FINGERPRINT>
# key N → expire → 2y → key N → repeat → save

# Export updated public key
gpg --armor --export <FINGERPRINT> > /mnt/usb/public-key-updated.asc

# Export updated master secret key (update backups!)
gpg --armor --export-secret-keys <FINGERPRINT> > /mnt/usb/master-secret-key.asc
```

### Publishing Commands (Daily Machine)

```bash
# Publish / update on keyservers
gpg --keyserver hkps://keys.openpgp.org --send-keys <FINGERPRINT>
gpg --keyserver hkps://keyserver.ubuntu.com --send-keys <FINGERPRINT>

# Export for Git forges (paste into web UI)
gpg --armor --export <FINGERPRINT>
```

---

## 23. Glossary

**Master key:** The top-level keypair in your certificate. Used only for certifying (binding) subkeys and UIDs. Kept offline.

**Subkey:** An independent keypair signed by the master key. Carries a specific capability: Sign, Encrypt, or Authenticate. Lives on the YubiKey.

**UID (User ID):** A name + email string attached to the master key via self-signature. Declares your identity. You can have multiple.

**Certificate:** The full bundle of master key + subkeys + UIDs + signatures. This is what "your public key" actually is.

**Fingerprint:** A 40-character hex string uniquely identifying a key. The authoritative way to reference a key.

**Key ID:** A shorter representation of the fingerprint (last 8 or 16 characters). Convenient but not globally unique — always prefer the full fingerprint for verification.

**Keyserver:** A public directory where people can look up GPG certificates by fingerprint or email.

**Stub:** A placeholder left on disk after a private key is moved to a smartcard. Tells GPG "this key exists on a card" so it knows to ask for the YubiKey.

**Certification (C):** The capability to sign (vouch for) other keys and UIDs. Only the master key has this.

**Self-signature:** A signature a key makes on its own components (UIDs, subkeys) to bind them together.

**Revocation certificate:** A pre-generated statement that, when published, marks your key as no longer valid. Emergency use only.

**Card slot:** The YubiKey has three OpenPGP slots: Signature, Encryption, Authentication — one subkey per slot.

**Touch policy:** A YubiKey setting requiring physical touch for each cryptographic operation, preventing silent misuse by malware.

---

## 24. Further Reading

### Essential References

- **drduh YubiKey Guide** — The most comprehensive community guide, updated regularly:
  https://github.com/drduh/YubiKey-Guide

- **GnuPG Manual** — Official documentation:
  https://www.gnupg.org/documentation/manuals/gnupg/

- **Arch Wiki: GnuPG** — Excellent practical reference regardless of your distro:
  https://wiki.archlinux.org/title/GnuPG

- **Debian Wiki: Subkeys** — Good explanation of the subkey model:
  https://wiki.debian.org/Subkeys

### Keyserver and Identity

- **keys.openpgp.org** — Modern keyserver with email verification:
  https://keys.openpgp.org/about

- **OpenPGP Best Practices** — Riseup's guide to safe defaults:
  https://riseup.net/en/security/message-security/openpgp/best-practices

### YubiKey-Specific

- **Yubico Developer Documentation** — Official technical reference:
  https://developers.yubico.com/

- **YubiKey Manager CLI** — ykman command reference:
  https://docs.yubico.com/software/yubikey/tools/ykman/

### Git Signing

- **Git Documentation: Signing Your Work:**
  https://git-scm.com/book/en/v2/Git-Tools-Signing-Your-Work

- **GitLab GPG Signed Commits:**
  https://docs.gitlab.com/ee/user/project/repository/signed_commits/gpg.html

- **GitHub GPG Commit Signature Verification:**
  https://docs.github.com/en/authentication/managing-commit-signature-verification

### Algorithm Choices

- **Ed25519 on YubiKey** — Yubico's page on elliptic curve support:
  https://developers.yubico.com/PGP/

- **Curve25519** — Background on the cryptographic primitives:
  https://cr.yp.to/ecdh.html

---

*This guide covers the complete lifecycle of a GPG-based developer identity backed by a YubiKey. The initial setup is the most involved step — after that, recurring maintenance is infrequent and straightforward. Protect your master key backups, keep your subkeys on hardware, and sign everything.*
