# Release verification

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
