# Election Manager Election Day Guide

Election managers have more privileges and responsibilities than poll workers on election day. Poll workers — and _only_ poll workers — perform the actual voter check-ins. Election managers are responsible for:

* Adding newly registered voters
* Updating voters' name changes
* Viewing statistics on voter check-ins and registrations (see [statistics-and-exports.md](statistics-and-exports.md "mention"))

Election managers also have permissions to do the following, as necessary:

* Toggling to and from absentee mode
* Undoing check-ins if a voter was checked in accidentally
* Reprinting check-in receipts
* Marking voters as inactive
* Updating voter addresses (although poll workers typically handle this)

## Adding New Voters

Election managers should navigate to the `Registration` tab to add newly registered voters. Enter the voter's information into the form. Only addresses associated with the precinct will be accepted. Select `Add Voter` to finish adding the voter. The printer will print a receipt with the details of the newly added voter.

<div><figure><img src=".gitbook/assets/vxpollbook-em-registration-filled.png" alt="" width="375"><figcaption></figcaption></figure> <figure><img src=".gitbook/assets/vxpollbook-em-voter-added.png" alt="" width="375"><figcaption></figcaption></figure></div>

{% hint style="info" %}
Adding a voter is not equivalent to a check-in. **The voter still needs to be checked in by a poll worker.** Typically, the new voter takes their new voter receipt to the check-in line where it is eventually stapled to the check-in receipt.&#x20;
{% endhint %}

## Updating Names

Election managers can navigate the full voter list under the `Voters` tab, where you can search for voters by scanning a driver's license or by manually searching their name. After you pull up the `Voter Details` page, select `Update Name`. Fill in the new name and select `Confirm Name Update` to finish. The printer will print a receipt with the details of the name change.

The voter will now appear under their updated name in search lists and on the check-in receipt.

<div><figure><img src=".gitbook/assets/vxpollbook-em-voters-search-results.png" alt="" width="375"><figcaption></figcaption></figure> <figure><img src=".gitbook/assets/vxpollbook-em-voter-details-update-name-highlighted.png" alt="" width="375"><figcaption></figcaption></figure> <figure><img src=".gitbook/assets/vxpollbook-em-update-name-filled.png" alt="" width="375"><figcaption></figcaption></figure></div>

## Setting Absentee Mode

VxPollBook can be in either precinct mode or absentee mode. In absentee mode, all check-ins by the poll worker are recorded as absentee check-ins.

VxPollBook can be switched between precinct and absentee mode during election day. For example, during slow times you might want to set one or more poll books to absentee mode to process absentee ballots, after which you would set them back to precinct mode.&#x20;

To change modes, navigate to the `Election` tab and select `Absentee Mode` or `Precinct Mode` to switch.

<div><figure><img src=".gitbook/assets/vxpollbook-em-election-screen.png" alt="" width="375"><figcaption></figcaption></figure> <figure><img src=".gitbook/assets/vxpollbook-em-election-absentee-mode-highlighted.png" alt="" width="375"><figcaption></figcaption></figure></div>

## Undoing Voter Check-Ins

If a voter was incorrectly checked in due to poll worker error, an election manager can undo that voter check-in. From the voter's `Voter Details` page, tap `Undo Check-In`, provide a reason in the confirmation modal, and select `Undo Check-In` again to confirm. The printer will print a receipt with the details of the undone check-in.&#x20;

<div><figure><img src=".gitbook/assets/vxpollbook-em-voter-details-undo-check-in-highlighted.png" alt="" width="375"><figcaption></figcaption></figure> <figure><img src=".gitbook/assets/vxpollbook-em-undo-check-in-modal-reason.png" alt="" width="375"><figcaption></figcaption></figure></div>

## Deleting New Registrations

If a new registrations was added in error, election managers can delete the registration. After the registration is deleted, it will still appear in the election manager voter list but will be removed from the poll worker voter list, making it impossible to check-in a voter under that registration. The deleted registration will also be subtracted from all relevant statistics.

It is not possible to delete a registration if the voter is already checked in, but an election manager can first undo the check-in and _then_ delete the registration.

It is not possible to delete registrations that were added prior to election day.

<div><figure><img src=".gitbook/assets/vxpollbook-em-voter-details-delete-registration-highlighted.png" alt="" width="375"><figcaption></figcaption></figure> <figure><img src=".gitbook/assets/vxpollbook-em-delete-registration-modal.png" alt="" width="375"><figcaption></figcaption></figure></div>

## Reprinting Check-In Receipts

Election managers can reprint voter check-in receipts. The most common reason you would need to reprint a receipt is if a receipt printer wasn't reloaded with paper before running out.&#x20;

Go to the `Voter` tab and navigate to the voter's `Voter Details` page. Select `Reprint Receipt`. The check-in receipt will reprint. It will clearly indicate that it is a reprinted receipt.

<div><figure><img src=".gitbook/assets/vxpollbook-em-voter-details-reprint-highlighted.png" alt="" width="375"><figcaption></figcaption></figure> <figure><img src=".gitbook/assets/vxpollbook-check-in-receipt-reprinted.png" alt="" width="188"><figcaption></figcaption></figure></div>

## Marking Voters as Inactive

In some cases, voters may be become inactive (e.g. pass away or become ineligible to vote) after the voter list is finalized and election is fully configured. When that happens, you may mark those voters as inactive in VxPollBook.&#x20;

Go to the `Voter` tab and navigate to the voter's `Voter Details` page. Select `Mark Voter Inactive` and then select `Mark Voter Inactive` again to confirm.

<div><figure><img src=".gitbook/assets/vxpollbook-em-voter-details-mark-inactive-highlighted.png" alt="" width="375"><figcaption></figcaption></figure> <figure><img src=".gitbook/assets/vxpollbook-em-mark-inactive-modal.png" alt="" width="375"><figcaption></figcaption></figure> <figure><img src=".gitbook/assets/vxpollbook-em-voter-details-inactive.png" alt="" width="375"><figcaption></figcaption></figure></div>
