# PasteDock support

PasteDock 1.0.0 is designed for macOS 26.0 and later. Start with the [official Help Center](https://pastedock.vercel.app/support) or the topics below.

## Installation and first launch

1. Download PasteDock from the [official Releases page](https://github.com/waleedrehman31/pastedock-releases/releases).
2. Compare the DMG's SHA-256 checksum with the checksum listed in the release details when available. In Terminal, run `shasum -a 256` followed by the path to the downloaded DMG.
3. Mount the disk image, drag PasteDock into Applications, and eject the image.
4. Launch PasteDock from Applications. Look for the overlapping-sheet icon in the menu bar. PasteDock is a menu bar utility.

Check the signing status in the release notes. Ad-hoc signed builds without Apple notarization may be blocked by macOS. If macOS reports that it cannot verify an app, consult [Apple's Gatekeeper guidance](https://support.apple.com/en-us/102445) and use only a trusted, verified download. If the warning says the app will harm your Mac or is damaged, stop and report the exact wording with sensitive information removed.

## Keyboard shortcuts

- Command + Shift + V opens or toggles the clipboard panel by default.
- Up and Down arrow keys move the selection.
- Return restores the selected entry to the system clipboard.
- Escape closes the panel.
- Command + F focuses search.
- Command + comma opens Settings from the panel.

Change or reset the global shortcut in Settings → General. If a different app reserves the same combination, try another shortcut and check the registration status.

## Accessibility permissions

Normal clipboard capture and copy-only restoration work without Accessibility access. Automatic Paste requires macOS Accessibility and event-posting access.

Open PasteDock Settings → General and switch on Automatic Paste to request approval. Alternatively, open Privacy → Accessibility to request permission or open System Settings. In System Settings → Privacy & Security → Accessibility, approve the installed PasteDock app. Return to PasteDock and refresh the permission status if needed. If macOS asks you to quit and reopen the app, follow that prompt.

Permissions can need renewed approval after the app is replaced or its signing identity changes. Check both the installed app location and the permission status. Use only a build from the official release page.

## Automatic paste

Automatic Paste is initially off. When enabled with permission, PasteDock restores the selected content, verifies the previously active application and attempts to send its paste shortcut. If the target changes, is unavailable or has protected input, PasteDock falls back to copying when possible.

If automatic paste fails, manually press Command + V in the destination. Check the permission state and Last copy action in Settings → General. Open the panel from the intended destination application, keep that application available, and try a non-sensitive sample in a regular text field.

## Clipboard history and retention

Open the panel and use All, Text, Links, Images or Files to filter the history. Search by words or prefixes in saved plain text and URLs. Select an item or press Return to restore it. Pin important entries and delete individual entries using the history controls.

Settings → History provides the current item count, storage usage, retention period, maximum entries and storage limit. Apply changes and run cleanup when required. Pinned items are preserved by retention cleanup and Clear Unpinned History. Clear All History removes pinned and unpinned items after confirmation.

PasteDock retains supported original representations and local media. Copying file references stores their URLs, and missing original files may be unavailable for restoration. Database storage can remain allocated after a history clear, and backups may retain previously deleted data.

## App exclusions and privacy

Open Settings → Privacy → Excluded applications, then Add Application or enter a bundle identifier. Remove an exclusion to resume capturing that application's clipboard changes. Source application attribution is best effort. Pause clipboard monitoring using Settings or the menu bar before copying sensitive content.

Clipboard history is stored locally under `~/Library/Application Support/PasteDock`. Known concealed and transient clipboard markers are filtered. Some applications can supply unmarked sensitive content, and rapid clipboard changes can be missed. See the [privacy policy](https://pastedock.vercel.app/privacy).

## Launch at login

Open Settings → General and enable Launch at login. If macOS requires approval, use the Login Items Settings button or open System Settings → General → Login Items & Extensions. Return to PasteDock to refresh the registration status. Install the app in a stable Applications location and verify the actual behavior at your next login. Disable the switch to unregister it.

## Updating PasteDock

Read the [release notes](https://github.com/waleedrehman31/pastedock-releases/releases) and download the new official build. Quit PasteDock from its menu bar menu. Back up local history if needed, replace the application at its existing installed location, and relaunch. History and preferences are designed to persist when application identity and the local data location remain compatible. Check Accessibility and Login Items status after an update.

## Uninstalling PasteDock

Turn off Launch at login, quit PasteDock from its menu bar menu, and remove PasteDock.app from Applications. Revoke Accessibility access in System Settings if desired.

By default, removing the application preserves local history and preferences for a later reinstall. If you specifically want to delete stored history, use Clear All History before uninstalling or remove the PasteDock folder at `~/Library/Application Support/PasteDock` after quitting and backing up anything you wish to keep. Deletion is permanent for those local records and may leave copies in backups.

## Reporting bugs

Check [existing issues](https://github.com/waleedrehman31/pastedock-releases/issues) and then choose Report a bug from the [issue forms](https://github.com/waleedrehman31/pastedock-releases/issues/new/choose). Include the app version, macOS version, architecture, reproduction steps, expected and actual behavior, and frequency.

Never upload clipboard history, passwords, tokens, personal documents, or sensitive screenshots. Redact any screenshots and use fictional clipboard examples.

## Requesting features

Choose Request a feature from the [issue forms](https://github.com/waleedrehman31/pastedock-releases/issues/new/choose) and describe the workflow, proposed improvement and alternatives. Search existing requests first. Submission does not guarantee a particular release date.

For suspected security vulnerabilities, use the [private security reporting policy](SECURITY.md).
