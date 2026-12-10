# Pre-Election Setup

Before each election, configure every poll book with the election's poll book package, program smart cards, and check that the poll books are connected. These steps are also available as the [Pre-Election Setup Checklist](pre-election-setup-checklist.md "mention").

## Get the Poll Book Package

VxPollBook is configured with a poll book package from VotingWorks. Once your voter list is final:

* [ ] Send your voter list and street list to VotingWorks support at [help@vx.support](mailto:help@vx.support)
* [ ] Copy the poll book package VotingWorks sends you onto a USB drive

## Configure VxPollBook

VotingWorks recommends configuring one poll book from the USB drive as a system administrator, then configuring the rest over the poll books' wireless network as an election manager.

{% hint style="info" %}
You don't need to set up the printers and barcode scanners to configure poll books or program smart cards.
{% endhint %}

### Configure as a System Administrator

Pick any poll book to configure first.

* [ ] Insert your system administrator card
* [ ] Enter your PIN
* [ ] Remove your system administrator card

<div><figure><img src="../.gitbook/assets/vxpollbook-locked-unconfigured.png" alt="Unconfigured VxPollBook asking for a system administrator or election manager card" width="375"><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/vxpollbook-unlock-enter-pin.png" alt="Enter Card PIN screen with a number pad" width="375"><figcaption></figcaption></figure></div>

<figure><img src="../.gitbook/assets/vxpollbook-unlock-remove-card.png" alt="Screen asking to remove the card to unlock VxPollBook" width="375"><figcaption></figcaption></figure>

* [ ] Insert the USB drive with the poll book package

VxPollBook loads your voter list.

<figure><img src="../.gitbook/assets/vxpollbook-sa-unconfigured-insert-usb.png" alt="Election page asking for a USB drive containing a poll book package" width="375"><figcaption></figcaption></figure>

* [ ] If your election has more than one precinct, select `Select Precinct...` and select the precinct this poll book will be used in

Each poll book can check in only voters whose addresses are in its precinct.

<div><figure><img src="../.gitbook/assets/vxpollbook-sa-election-select-precinct.png" alt="Election page after configuring, with the precinct dropdown showing Select Precinct" width="375"><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/vxpollbook-sa-election-screen.png" alt="Election page with Precinct 1 selected" width="375"><figcaption></figcaption></figure></div>

The first poll book is now configured. Configure the rest over the network as an election manager, after you program election manager cards (see [Program Smart Cards](#program-smart-cards)).

### Configure as an Election Manager

An election manager configures a poll book by connecting to one that's already configured. On each remaining poll book:

* [ ] Insert an election manager card programmed for this election
* [ ] Enter your PIN
* [ ] Remove your election manager card

VxPollBook loads your voter list from the configured poll book.

* [ ] If your election has more than one precinct, select `Select Precinct...` and select the precinct this poll book will be used in

<div><figure><img src="../.gitbook/assets/vxpollbook-sa-election-select-precinct.png" alt="Election page after configuring, with the precinct dropdown showing Select Precinct" width="375"><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/vxpollbook-sa-election-screen.png" alt="Election page with Precinct 1 selected" width="375"><figcaption></figcaption></figure></div>

All of your poll books are now configured.

## Check Network Details

Once every poll book is configured, confirm that they're all connected:

* [ ] Select the network icon in the status bar to open the "Network Details" table

<figure><img src="../.gitbook/assets/vxpollbook-sa-election-network-status-highlighted.png" alt="Election page with the network icon in the status bar highlighted" width="375"><figcaption></figcaption></figure>

* [ ] Confirm the number of poll books matches the number you set up
* [ ] Confirm the election hash in the "Election" column is the same for every poll book
* [ ] Confirm the poll books in the same precinct show as "Synced"

<figure><img src="../.gitbook/assets/vxpollbook-network-details-statuses.png" alt="Network Details table listing poll books with the statuses Synced, Different Precinct, Lost Connection, Powered Off, and Incompatible Machine" width="375"><figcaption></figcaption></figure>

If your election has only one precinct, every poll book should show as "Synced".

## Program Smart Cards

For each election, program election manager and poll worker cards for that election. You can program them at VxAdmin or at VxPollBook.

{% hint style="info" %}
If you also use VxSuite, program all of your cards at VxAdmin. Cards programmed at VxAdmin work with VxPollBook, but cards programmed at VxPollBook don't work with VxSuite.
{% endhint %}

* [ ] Log in with a system administrator card
* [ ] Select `Smart Cards` from the side menu
* [ ] Insert a blank card
* [ ] Select `Program Election Manager Card`, `Program Poll Worker Card`, or `Program System Administrator Card`

<figure><img src="../.gitbook/assets/vxpollbook-sa-smart-cards-blank-card.png" alt="Smart Cards page with a blank card inserted and buttons to program an election manager, poll worker, or system administrator card" width="375"><figcaption></figcaption></figure>

* [ ] For an election manager or system administrator card, record the PIN shown on screen and keep it secure
* [ ] Remove the card
* [ ] Repeat for each card

<div><figure><img src="../.gitbook/assets/vxpollbook-sa-smart-cards-em-programmed.png" alt="Smart Cards page confirming an election manager card was programmed and showing its new PIN" width="375"><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/vxpollbook-sa-smart-cards-pw-programmed.png" alt="Smart Cards page confirming a poll worker card was programmed" width="375"><figcaption></figcaption></figure></div>

## Check the Date and Time

For each election, check the date and time on each poll book:

* [ ] Confirm the date and time in the status bar are correct
* [ ] If they aren't, select `Settings` from the side menu and select `Set Date and Time`
* [ ] Set the date and time, and select `Save`

<div><figure><img src="../.gitbook/assets/vxpollbook-sa-settings.png" alt="Settings page with the Set Date and Time button" width="375"><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/vxpollbook-sa-set-date-and-time.png" alt="Set Date and Time dialog with date, time, and time zone dropdowns" width="375"><figcaption></figcaption></figure></div>

## Plan for Absentee Mode

In absentee mode, VxPollBook records every check-in as an absentee check-in. An election manager can switch any poll book between precinct mode and absentee mode at any time. You can either:

* **Switch modes during election day:** start in precinct mode for the morning rush, switch to absentee mode during the quiet afternoon to process absentee ballots, and switch back to precinct mode before the evening rush.
* **Set aside absentee poll books ahead of time:** during configuration, decide which poll books will process absentee ballots and switch them to absentee mode then.

VotingWorks recommends switching modes during election day, so that more poll books are available for precinct check-ins at the busiest times, but either way works. To switch modes, see [Switch Between Precinct and Absentee Mode](../election-manager-election-day-guide.md#switch-between-precinct-and-absentee-mode).
