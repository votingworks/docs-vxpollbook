# Election Manager Election Day Guide

Election managers have more permissions and responsibilities than poll workers on election day. Only poll workers check in voters. Election managers are responsible for:

* Adding newly registered voters
* Updating voters' names
* Viewing check-in and registration statistics (see [Statistics & Exports](statistics-and-exports.md "mention"))

Election managers can also, as needed:

* Switch poll books between precinct mode and absentee mode
* Undo a check-in when the wrong voter was checked in
* Reprint check-in receipts
* Mark voters as inactive
* Update voters' addresses (although poll workers usually do this)

## Add a New Voter

Add voters who register on election day. VxPollBook accepts only addresses in the poll book's precinct.

* [ ] Select `Registration` from the side menu
* [ ] Enter the voter's information
* [ ] Select `Add Voter`

After `Add Voter` is selected, VxPollBook confirms that the voter has been added and prints a receipt with the new voter's details.

<div><figure><img src=".gitbook/assets/vxpollbook-em-registration-filled-add-voter-highlighted.png" alt="Voter Registration form filled in with the new voter's name, address, and party, with the Add Voter button highlighted" width="375"><figcaption></figcaption></figure> <figure><img src=".gitbook/assets/vxpollbook-em-voter-added.png" alt="Voter Added screen confirming the voter has been added" width="375"><figcaption></figcaption></figure></div>

{% hint style="info" %}
Adding a voter doesn't check them in: a poll worker still needs to check in the voter. Usually the voter takes the new voter receipt to the check-in line, where it's stapled to their check-in receipt.
{% endhint %}

## Update a Voter's Name

* [ ] Select `Voters` from the side menu
* [ ] Scan the voter's driver's license or search for their name
* [ ] Select `View Details` next to the voter
* [ ] Select `Update Name`
* [ ] Enter the new name
* [ ] Select `Confirm Name Update`

After `Confirm Name Update` is selected, VxPollBook confirms the new name and prints a receipt with the name change. The voter now appears under their new name in searches and on their check-in receipt.

<div><figure><img src=".gitbook/assets/vxpollbook-em-voters-search-results-view-details-highlighted.png" alt="Voters page with the voter in the search results and the View Details button highlighted" width="375"><figcaption></figcaption></figure> <figure><img src=".gitbook/assets/vxpollbook-em-voter-details-update-name-highlighted.png" alt="Voter Details page with the Update Name button highlighted" width="375"><figcaption></figcaption></figure></div>

<div><figure><img src=".gitbook/assets/vxpollbook-em-update-name-filled-confirm-highlighted.png" alt="Update Voter Name form with the new last name entered and the Confirm Name Update button highlighted" width="375"><figcaption></figcaption></figure> <figure><img src=".gitbook/assets/vxpollbook-em-name-updated.png" alt="Voter Name Updated screen confirming the new name" width="375"><figcaption></figcaption></figure></div>

## Switch Between Precinct and Absentee Mode

In absentee mode, VxPollBook records every check-in as an absentee check-in. You can switch a poll book's mode at any time: for example, switch one or more poll books to absentee mode during a quiet period to process absentee ballots, then switch them back to precinct mode.

* [ ] Select `Election` from the side menu
* [ ] Select `Absentee Mode` or `Precinct Mode`

<figure><img src=".gitbook/assets/vxpollbook-em-election-absentee-mode-highlighted.png" alt="Election page with the Absentee Mode button highlighted" width="375"><figcaption></figcaption></figure>

## Undo a Check-In

If a poll worker checked in the wrong voter, undo the check-in.

* [ ] Select `Voters` from the side menu
* [ ] Find the voter and select `View Details`
* [ ] Select `Undo Check-In`
* [ ] Enter the reason for undoing the check-in
* [ ] Select `Undo Check-In` to confirm

After the check-in is undone, VxPollBook prints a receipt with the details of the undone check-in.

<div><figure><img src=".gitbook/assets/vxpollbook-em-voter-details-undo-check-in-highlighted.png" alt="Voter Details page for a checked-in voter with the Undo Check-In button highlighted" width="375"><figcaption></figcaption></figure> <figure><img src=".gitbook/assets/vxpollbook-em-undo-check-in-modal-reason-confirm-highlighted.png" alt="Undo Check-In dialog with a reason entered and the Undo Check-In button highlighted" width="375"><figcaption></figcaption></figure></div>

## Delete a New Registration

If a new registration was added by mistake, delete it.

* [ ] Select `Voters` from the side menu
* [ ] Find the voter and select `View Details`
* [ ] Select `Delete Registration`
* [ ] Select `Delete Registration` to confirm

<div><figure><img src=".gitbook/assets/vxpollbook-em-voter-details-delete-registration-highlighted.png" alt="Voter Details page for a new registration with the Delete Registration button highlighted" width="375"><figcaption></figcaption></figure> <figure><img src=".gitbook/assets/vxpollbook-em-delete-registration-modal-confirm-highlighted.png" alt="Delete Registration dialog explaining the voter will be excluded from all counts, with the Delete Registration button highlighted" width="375"><figcaption></figcaption></figure></div>

The deleted registration still appears in the election manager's voter list, but poll workers can't find it to check in, and it's removed from the statistics.

You can't delete the registration of a voter who is already checked in. Undo the check-in first, then delete the registration.

You can't delete registrations added before election day.

## Reprint a Check-In Receipt

Reprint a check-in receipt when one didn't print, most often because the printer ran out of paper.

* [ ] Select `Voters` from the side menu
* [ ] Find the voter and select `View Details`
* [ ] Select `Reprint Receipt`

After `Reprint Receipt` is selected, VxPollBook prints the check-in receipt again, marked "Reprinted".

<figure><img src=".gitbook/assets/vxpollbook-em-voter-details-reprint-highlighted.png" alt="Voter Details page for a checked-in voter with the Reprint Receipt button highlighted" width="375"><figcaption></figcaption></figure>

<figure><img src=".gitbook/assets/vxpollbook-check-in-receipt-reprinted.png" alt="Check-in receipt with REPRINTED at the top and bottom" width="188"><figcaption></figcaption></figure>

## Mark a Voter as Inactive

If a voter becomes ineligible after the voter list is final (e.g., the voter passes away), mark the voter as inactive.

* [ ] Select `Voters` from the side menu
* [ ] Find the voter and select `View Details`
* [ ] Select `Mark Voter Inactive`
* [ ] Select `Mark Voter Inactive` to confirm

<div><figure><img src=".gitbook/assets/vxpollbook-em-voter-details-mark-inactive-highlighted.png" alt="Voter Details page with the Mark Voter Inactive button highlighted" width="375"><figcaption></figcaption></figure> <figure><img src=".gitbook/assets/vxpollbook-em-mark-inactive-modal-confirm-highlighted.png" alt="Mark Voter Inactive dialog warning that any attempt to check in the voter will produce a warning, with the Mark Voter Inactive button highlighted" width="375"><figcaption></figcaption></figure></div>

After the voter is marked inactive, the voter's "Voter Details" page shows "Voter Inactive".

<figure><img src=".gitbook/assets/vxpollbook-em-voter-details-inactive.png" alt="Voter Details page showing Voter Inactive" width="375"><figcaption></figcaption></figure>
