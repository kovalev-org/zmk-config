# Security of the Keyball39

What can go wrong with this keyboard, how likely it is, and what to do about it.

**Status on 2026-12-26: nothing on this page has been patched.** Everything here
comes from reading the source and the build configuration of the pinned versions
(ZMK [`0331b7d`](https://github.com/zmkfirmware/zmk/tree/0331b7d16e80954b807917f9323e59ffc1e3b626),
Zephyr 4.1.0 as ZMK's fork
[`58a5874`](https://github.com/zmkfirmware/zephyr/tree/58a5874a446ace2893a196848282d271a551e512)).
None of the attacks has been tried on the device or over the air.

## Summary

Recorded radio traffic can't be read: both wireless links are encrypted. The weak
spots are a device that *pretends* to be the computer or the left half, and
someone who gets hold of the keyboard itself.

| # | Risk | What the attacker needs | What they get |
| --- | --- | --- | --- |
| [1](#1-a-fake-computer-can-receive-key-presses) | Fake computer | Radio range, while the real computer is not connected | What is typed during that time |
| [2](#2-a-fake-left-half-can-press-keys) | Fake left half | Radio range, while the real left half is not connected | Can type on the computer |
| [3](#3-pairing-does-not-verify-the-other-side) | Interference during pairing | Radio range at the moment of pairing | Everything sent over that link |
| [4](#4-an-empty-bluetooth-slot-accepts-anyone) | Empty Bluetooth slot | Radio range, while an empty slot is selected | A pairing with the keyboard |
| [5](#5-bluetooth-can-be-crashed-from-nearby) | Crash | Radio range, while a half is not connected | A keyboard that stops working until restarted, possibly more |
| [6](#6-the-keyboard-in-someone-elses-hands) | Stolen or borrowed keyboard | The keyboard and a USB cable | TOTP secrets and Bluetooth keys |
| [7](#7-programs-on-a-paired-computer) | Malicious program on a paired computer | To run on that computer | Can overwrite TOTP slots, not read the secrets |
| [8](#8-the-keyboard-can-be-recognised) | Tracking | Radio range | Knows this keyboard is nearby |

## How the links work

- **Left half to right half:** Bluetooth LE, always. USB on the right half doesn't
  change that.
- **Right half to computer:** USB or Bluetooth LE. When both are available the
  firmware prefers USB by default.

The right half runs the keymap. The left half only reports which key positions
are pressed.

## What already protects them

- **Encryption with strong keys.** Both links use LE Secure Connections with
  128-bit keys. The older, weaker "legacy" pairing is refused. Recording the
  pairing doesn't reveal the key.
- **The left half sends key presses only over an encrypted link.**
- **An existing pairing can't be replaced** by a new device.
- **TOTP secrets can't be read back over Bluetooth.** There is no command for it.
- **ZMK Studio is off,** so a program on a paired computer can't rebind keys.

## Risks

### 1. A fake computer can receive key presses

**What happens.** Bluetooth LE devices first connect, without a key, and turn on
encryption afterwards. A device that copies the computer's Bluetooth address can
connect and then ignore the keyboard's request to encrypt. The keyboard should
send nothing at that point, but it sends key presses unencrypted.

**When.** Only while the real computer is not connected over Bluetooth and the
keyboard is not typing over USB. The sign is that typed text doesn't appear on
the computer. Earlier typing stays unreadable.

**Cause.** [CVE-2026-2411](https://github.com/zephyrproject-rtos/zephyr/security/advisories/GHSA-4w3r-v9q9-4462)
in Zephyr. Before sending, Zephyr checks whether the data requires encryption
([`gatt.c:2514`](https://github.com/zmkfirmware/zephyr/blob/58a5874a446ace2893a196848282d271a551e512/subsys/bluetooth/host/gatt.c#L2514)),
but ZMK hands it the public description of the keyboard data instead of the data
itself
([`hog.c:320`](https://github.com/zmkfirmware/zmk/blob/0331b7d16e80954b807917f9323e59ffc1e3b626/app/src/hog.c#L320),
also lines 372 and 425), so the check always passes. The advisory describes an
unknown device; that a copied address is enough here follows from the keyboard
restoring the computer's saved settings by address alone.

**Fix.** Zephyr fixed it in 4.3.1 and 4.4.2. This firmware uses 4.1.0, and so
does ZMK `main`, so updating ZMK doesn't help yet. The open
[pull request to move ZMK to Zephyr 4.4.0](https://github.com/zmkfirmware/zmk/pull/3387)
targets a version that is still affected. A local fix would be to point those
three lines in `hog.c` at the data itself.

### 2. A fake left half can press keys

**What happens.** A device that copies the left half's Bluetooth address can
connect to the right half and report key presses, and the right half types them
on the computer. It can press any key in the keymap, including the ones that
clear a Bluetooth pairing or type a TOTP code. It can't see what is typed.

**When.** Only while the real left half is off, out of range or otherwise
disconnected. Using USB doesn't prevent it.

**Cause.** The right half never checks that the link is encrypted before
accepting key presses
([`central.c:349`](https://github.com/zmkfirmware/zmk/blob/0331b7d16e80954b807917f9323e59ffc1e3b626/app/src/split/bluetooth/central.c#L349)).
It relies on the left half to insist on encryption, which the real one does.

**Fix.** None available. ZMK `main` had the same code on 2026-12-25, and a search
found no public report. A local fix would be to ignore key presses until the link
is encrypted.

### 3. Pairing does not verify the other side

Neither link shows or asks for a code when pairing, so someone who actively
interferes at that moment can put themselves in between and stay there. Once
pairing has finished safely, this is no longer possible.
[ZMK's documentation](https://zmk.dev/docs/features/bluetooth) describes the same
limitation.

[`CONFIG_ZMK_BLE_PASSKEY_ENTRY`](https://zmk.dev/docs/config/bluetooth) (off here)
makes you type a code on the keyboard when pairing with a computer. It requires
re-pairing every computer, doesn't cover the link between the halves, and doesn't
fix risks 1 and 2.

### 4. An empty Bluetooth slot accepts anyone

While a slot (`BT_SEL 0` to `3` on the Sys layer) without a paired computer is
selected, the keyboard accepts the first device that asks to pair. That device
then receives whatever is typed over Bluetooth on that slot, and can reach the
TOTP service like any paired computer (risk 7).

### 5. Bluetooth can be crashed from nearby

This Zephyr version lacks several published security fixes. The attacker first has
to connect, so a half is exposed while it is waiting for its usual connection:
the right half to the computer, the left half to the right one. These affect the
firmware or may do so:

| CVE | Effect | Affects |
| --- | --- | --- |
| [CVE-2025-12890](https://github.com/zephyrproject-rtos/zephyr/security/advisories/GHSA-8hrf-pfww-83v9) | A malformed connection request crashes the device. The advisory reproduced it on the same chip (nRF52840) | Both halves |
| [CVE-2026-19739](https://github.com/zephyrproject-rtos/zephyr/security/advisories/GHSA-84v8-vgp5-4vc9) | Unexpected packets during a connection update crash Bluetooth or use up its memory | Both halves |
| [CVE-2026-19740](https://github.com/zephyrproject-rtos/zephyr/security/advisories/GHSA-rgw4-3qr8-pp36) | The same during a radio speed (PHY) change | Both halves |
| [CVE-2025-7403](https://github.com/zephyrproject-rtos/zephyr/security/advisories/GHSA-9r46-cqqw-6j2j) | Memory corruption when a device disconnects at the wrong moment. The advisory considers running attacker code possible | Fix is missing. Whether it can be triggered here was not established |

<details>
<summary>Zephyr Bluetooth LE advisories that don't apply</summary>

| CVE | Why not |
| --- | --- |
| [CVE-2025-10456](https://github.com/zephyrproject-rtos/zephyr/security/advisories/GHSA-hcc8-3qr7-c9m8), [CVE-2025-10457](https://github.com/zephyrproject-rtos/zephyr/security/advisories/GHSA-xqj6-vh76-2vv8), [CVE-2025-10458](https://github.com/zephyrproject-rtos/zephyr/security/advisories/GHSA-vmww-237q-2fwp), [CVE-2026-5068](https://github.com/zephyrproject-rtos/zephyr/security/advisories/GHSA-qrcq-hxwj-mqxm), [CVE-2026-19935](https://github.com/zephyrproject-rtos/zephyr/security/advisories/GHSA-6gp4-cwf7-2vp8) | The code is left out: `CONFIG_BT_L2CAP_DYNAMIC_CHANNEL` is off |
| [CVE-2026-10685](https://github.com/zephyrproject-rtos/zephyr/security/advisories/GHSA-29xh-jm2m-4qvx) | ZMK doesn't use the callback involved |
| [CVE-2026-11368](https://github.com/zephyrproject-rtos/zephyr/security/advisories/GHSA-85vg-gwc4-77g7) | Affects Zephyr 4.4 only |
| [CVE-2026-12236](https://github.com/zephyrproject-rtos/zephyr/security/advisories/GHSA-483r-jq2x-5cp9) | Used only with `CONFIG_ZMK_INPUT_SPLIT`, which is off |
| [CVE-2026-19738](https://github.com/zephyrproject-rtos/zephyr/security/advisories/GHSA-6mcj-5jw8-ff36) | Bluetooth audio channels are off |
| [CVE-2026-19938](https://github.com/zephyrproject-rtos/zephyr/security/advisories/GHSA-p3r4-qw98-j59m) | `CONFIG_BT_SIGNING` is off |
| [CVE-2026-81039](https://github.com/zephyrproject-rtos/zephyr/security/advisories/GHSA-5jw9-rp59-ch2q) | `CONFIG_BT_EXT_ADV` is off |
| [CVE-2026-85034](https://github.com/zephyrproject-rtos/zephyr/security/advisories/GHSA-47vq-phhp-rhxq) | The receive buffer (69 bytes) is too small for the oversized value |

Advisories for Bluetooth Classic, Mesh, LE Audio, optional services that aren't
compiled in and other vendors' chips were left out. The list comes from
[Zephyr's vulnerability page](https://docs.zephyrproject.org/latest/security/vulnerabilities.html)
as of 2026-12-25. CVE-2026-10687 and CVE-2026-10772 had no published details.

</details>

### 6. The keyboard in someone else's hands

The TOTP secrets and the Bluetooth keys are stored unencrypted in flash. No
special tools are needed to get at them: the
[bootloader](https://github.com/adafruit/Adafruit_nRF52_Bootloader) accepts
unsigned firmware over USB by default, and the stored data survives reflashing, so
someone can flash a firmware that reads it out. A debug probe works as well.

With the Bluetooth keys, an attacker can pose as the keyboard and decrypt earlier
recordings of its traffic.

If the keyboard is lost, remove its pairing from every computer and replace every
TOTP secret stored on it.

### 7. Programs on a paired computer

Any program on a paired computer can use the TOTP service without asking. It can
read slot labels, overwrite, swap or delete slots, and set the keyboard's clock.
It can't read the secrets. Such a program could usually record typing on that
computer anyway, which nothing in the keyboard can prevent.

### 8. The keyboard can be recognised

Both halves use a fixed Bluetooth address (`CONFIG_BT_PRIVACY` is off), and the
right half announces itself as "Keyball39" when it isn't connected. Someone nearby
can tell that this particular keyboard is present.

## Recommendations

1. Use USB for sensitive typing. This avoids risk 1, but not risk 2.
2. Keep the left half switched on while the right half is in use.
3. Pair only in a place you trust.
4. Don't leave an empty Bluetooth slot selected.
5. If text stops appearing on the computer, stop typing and check the connection.
6. Keep a backup of every TOTP secret, and treat a lost keyboard as leaked secrets.

## Keeping this page current

Check it again whenever the ZMK or Zephyr revision in
[`config/west.yml`](../config/west.yml) changes. Risks 1 and 2 are fixed when:

- **Risk 1:** `bt_gatt_notify_cb()` in Zephyr's `gatt.c` calls
  `bt_gatt_attr_resolve_value()`, or `hog.c` no longer passes `attrs[5]`,
  `attrs[9]` and `attrs[13]`.
- **Risk 2:** `split_central_notify_func()` in ZMK's `central.c` checks the
  link's security level before using the data.
