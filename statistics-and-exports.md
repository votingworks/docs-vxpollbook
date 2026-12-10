# Statistics & Exports

Election managers can see live check-in and registration statistics, print a statistics summary receipt, and export the voter history.

## Statistics Page

Select `Statistics` from the side menu to see live counts of check-ins and new voters. Use the page on election day to follow turnout, and after the polls close for the numbers you report.

<figure><img src=".gitbook/assets/vxpollbook-em-statistics-general.png" alt="Statistics page showing check-in totals, voter totals, and a precinct voter throughput chart" width="375"><figcaption></figcaption></figure>

Select `15m`, `30m`, or `1h` above the "Precinct Voter Throughput" chart to show check-ins in 15-minute, 30-minute, or 1-hour intervals.

### General Elections

In a general election, select `Dem`, `Rep`, or `Und` next to the "Voters" heading to see registered voters by party.

<figure><img src=".gitbook/assets/vxpollbook-em-statistics-general-dem-highlighted.png" alt="Statistics page for a general election with the Dem toggle next to Voters highlighted" width="375"><figcaption></figcaption></figure>

### Primary Elections

In a primary, select `Dem` or `Rep` in the top right of the page to see that party's check-ins and throughput chart. Undeclared voters have no check-in totals of their own, since each one chooses a party's primary. Select `Und` to see how many undeclared voters chose each party.

<div><figure><img src=".gitbook/assets/vxpollbook-em-statistics-primary-dem-highlighted.png" alt="Statistics page for a primary with the Dem toggle in the top right highlighted" width="375"><figcaption></figcaption></figure> <figure><img src=".gitbook/assets/vxpollbook-em-statistics-primary-und-highlighted.png" alt="Statistics page for a primary with the Und toggle highlighted, showing how many undeclared voters declared for each party" width="375"><figcaption></figcaption></figure></div>

## Print the Statistics Summary Receipt

The statistics summary receipt has all of the election's statistics, plus a few counts the page doesn't show, such as name changes and address changes. VotingWorks recommends printing it after the polls close to help with end-of-night reconciliation.

* [ ] With the receipt printer connected, select `Print All` in the top right corner of the "Statistics" page

<div><figure><img src=".gitbook/assets/vxpollbook-statistics-receipt-general-printed.png" alt="Statistics summary receipt for a general election, with imported, added, and total voters by party, check-ins, and other counts" width="283"><figcaption></figcaption></figure> <figure><img src=".gitbook/assets/vxpollbook-statistics-receipt-primary-printed.png" alt="Statistics summary receipt for a primary, which adds each party's check-ins and the party choices of undeclared voters" width="283"><figcaption></figcaption></figure></div>

## Export the Voter History

The voter history is a comma-separated values (CSV) file listing every check-in, often used to move check-in data to another system. For each check-in, it shows:

* Whether the check-in was absentee
* Whether the voter was newly registered
* Whether the voter's address changed
* Whether the voter's name changed
* The state of the driver's license, if out of state
* The party an undeclared voter chose in a primary
* The time of the check-in
* The voter's name, address, and voter ID

To export the voter history:

* [ ] Log in with an election manager card
* [ ] Select `Voters` from the side menu
* [ ] Select `Export Voter History`
* [ ] If a USB drive isn't inserted, insert one
* [ ] Select `Export`

After `Export` is selected, VxPollBook saves the voter history to the USB drive.

<div><figure><img src=".gitbook/assets/vxpollbook-em-voters-export-highlighted.png" alt="Voters page with the Export Voter History button highlighted" width="375"><figcaption></figcaption></figure> <figure><img src=".gitbook/assets/vxpollbook-em-export-voter-history-modal-export-highlighted.png" alt="Export Voter History dialog saying the voter history will be exported to the inserted USB drive, with the Export button highlighted" width="375"><figcaption></figcaption></figure></div>
