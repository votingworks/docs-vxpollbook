---
layout:
  width: default
  title:
    visible: true
  description:
    visible: false
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# Troubleshooting FAQs

This page suggests steps to take for common problems.

## VxPollBook Isn't Connected to All the Other Poll Books

The number next to the network icon in the status bar is how many poll books are connected, including this one. It should match the number of poll books in use.

<figure><img src=".gitbook/assets/vxpollbook-status-bar-network.png" alt="Network icon in the status bar with the number 3" width="70"><figcaption></figcaption></figure>

If the number is lower, the poll books may be too far apart. Select the network icon to see which poll books are connected and which aren't.

<figure><img src=".gitbook/assets/vxpollbook-network-details-statuses.png" alt="Network Details table listing poll books with the statuses Synced, Different Precinct, Lost Connection, Powered Off, and Incompatible Machine" width="375"><figcaption></figcaption></figure>

If the poll books are close together (within 25 yards, with no walls between them) and still don't see each other, or there's a warning sign next to the network icon, select the network icon and select `Reset Network`. Wait a minute for the poll books to reconnect. If the number still isn't what you expect, restart the laptop.

## VxPollBook Shows "No Printer Detected"

Confirm all of the following:

* The printer is connected to the laptop
* The printer is plugged in and its power light is on
* The printer has paper

If they're all true and the printer still isn't detected, unplug its USB cable and plug it back in. If that doesn't work, restart the laptop.

## VxPollBook Prints Blank Receipts

The paper roll is probably in upside down. Open the printer, turn the roll over, and close the printer.

## The Barcode Scanner Doesn't Scan Barcodes

Unplug the barcode scanner and plug it back in. If that doesn't work, restart the laptop.

## VxPollBook Says the USB Drive Isn't Connected When It Is

Remove the USB drive and insert it again. If that doesn't work, restart the laptop.
