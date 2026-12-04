# Release verification

## Ace OS 0.1.25 desktop update

I verified the desktop upgrade from 0.1.24, graphical sign-in, account switching, Recovery, and Mousepad install, launch and removal in the AMD64 VM. The VM installed IGA Preview 30 through the signed channel and opened a page from its desktop entry. I signed the exact packages on the Pi and verified that APT offers both over HTTPS.

[VM run](https://github.com/AceMedia/ace-os/actions/runs/47433030725) · [Surface testing checklist](https://github.com/AceMedia/ace-os/blob/main/docs/surface-preparation.md#test-an-existing-installation)

## Ace OS 0.1.24 desktop update

I tested the clean installation, graphical sign-in and signed upgrade from 0.1.23 on a disposable AMD64 VM. I verified 0.1.24 after reboot, switched accounts and returned to the first session. I also tested Mousepad from Ace Store through catalogue refresh, install, launch and removal, and verified a Recovery backup without changing the NTFS source.

I signed the exact tested package on the Pi, then verified the public HTTPS signature, index and package bytes. A separate APT client offered 0.1.24. On an existing install, open Ace Updates and choose **Check Ace channel**, then **Install Ace update**.

[VM results and offline installer artefact](https://github.com/AceMedia/ace-os/actions/runs/47319298549)

## Ace OS 0.1.23 desktop update

I tested a clean install and graphical sign-in in a disposable AMD64 VM, then used the signed channel to move from 0.1.22 to 0.1.23. The installed version persisted after reboot. I signed in to a second local account and returned to the first session.

The Pi signed the exact tested package. I verified the HTTPS archive signature, index and package bytes, then checked that a separate APT client offered 0.1.23. On an existing installation, open Ace Updates and choose **Check Ace channel**, then **Install Ace update**. [VM and signed-channel evidence](https://github.com/AceMedia/ace-os/actions/runs/47305882180)

## Ace OS 0.1.22

I tested the exact build on disposable AMD64 VM disks. The guest started from the offline installer, completed a fresh install and signed in graphically from the installed disk with the ISO detached. Ace Updates accepted the signed upgrade from 0.1.21 and kept 0.1.22 after reboot. The test also switched to a second account and returned to the original session.

The Recovery test browsed an NTFS fixture read-only, copied it to a separate destination and verified the backup. Its source checksum was unchanged. Cancelling the drive review left the disposable install disk blank.

[Release run, screenshots and exact offline ISO](https://github.com/AceMedia/ace-os/actions/runs/47292872710)

## Hosted update

I signed the tested package on the Pi. The public HTTPS archive signature and downloaded package matched the staged release, and APT offered 0.1.22. Open Ace Updates and choose **Check Ace channel** to see what the signed channel offers now.

[Signed update guide](https://github.com/AceMedia/ace-os/blob/main/docs/signed-updates.md)

## Hardware

The VM verifies installation and update behaviour against virtual hardware. The physical Surface trackpad, touch, Wi-Fi and hardware Vulkan each have their own test record.

[Surface trial guide](https://github.com/AceMedia/ace-os/blob/main/docs/surface-preparation.md)
