# Demo traps: Amazon EC2 User Guide for Linux (Markdown)

These traps test whether Pelcrow finds real disagreements and leaves look-alikes alone. Some are edits planted in
existing pages; the rest were already in the guide. "Should flag" means two places disagree about one thing. "Must
not flag" means the places only look alike: different things, or one thing under different conditions. "Should
agree" means one thing stated in several places with the same value.

This guide is plain Markdown with no markup that names what a sentence is about, so Pelcrow has to rely on tables,
headings and the sentence itself. It also has a page of dated history (`DocumentHistory.md`) full of old values, and
example walkthroughs with made-up prices.

The machine-readable list, with the exact text of every planted edit and the original it replaced, is `demo-traps.json`.

## At a glance

| Trap | Expect | Kind | What |
| --- | --- | --- | --- |
| EC2-C01 | Should flag | A copy edited in one place | Normalization factor for 2xlarge: 16 in one copy of the table, 12 in the other |
| EC2-C02 | Should flag | Disagrees after unit conversion | User data size limit: 16 KB in the quotas table, 16 MB on the user data page |
| EC2-C03 | Should flag | A sentence vs a table | gp3 volume size: up to 16 TiB in the volume types table, up to 64 TiB on the gp3 page |
| EC2-C04 | Should flag | Two procedures, one limit | Snapshot tags: up to 50 in "Create Amazon EBS snapshots", up to 10 on Outposts |
| EC2-F01 | Must not flag | Same value in different units | gp2 volume size: up to 16 TiB in the table, up to 16,384 GiB on the gp2 page |
| EC2-F02 | Must not flag | A dated history entry | 2014 history: "General Purpose SSD volumes can range in size from 1 GiB to 1 TiB" |
| EC2-F03 | Must not flag | A condition | io2 sizes: up to 16 TiB, or up to 64 TiB with Block Express |
| EC2-F04 | Must not flag | A threshold, not the limit | "gp2 volumes smaller than 1 TiB ... can burst to 3,000 IOPS" |
| EC2-F05 | Must not flag | Example values | Instance weight and price per unit hour in the Spot and EC2 Fleet walkthroughs |
| EC2-S01 | Should agree | Prose and table agree | gp3 maximum IOPS: 16,000 on the gp3 page and in the volume types table |

4 should be flagged, 5 must not be flagged, 1 should agree.

## The traps

### EC2-C01: Normalization factor for 2xlarge: 16 in one copy of the table, 12 in the other

**Expect:** Should flag. **Kind:** A copy edited in one place.

The **Instance size / Normalization factor** table appears in **How Reserved Instances are applied** and in
**Modify Reserved Instances**. In the second copy, 2xlarge now has a factor of 12. The first copy says 16. Every
other row still matches.

**Planted:**

- `doc_source/ri-modifying.md`: 2xlarge factor changed from 16 to 12

**Where:**

- `doc_source/apply_ri.md`: the unchanged copy

**Needs:** PEL-781 rule 6 (copies)

### EC2-C02: User data size limit: 16 KB in the quotas table, 16 MB on the user data page

**Expect:** Should flag. **Kind:** Disagrees after unit conversion.

**Fleet quotas** says user data in a launch specification can be 16 KB. **Work with instance user data** now
says 16 MB, a typo that a reader might not notice. The number is the same; the unit makes them a thousand times
apart.

**Planted:**

- `doc_source/instancedata-add-user-data.md`: "16 KB" changed to "16 MB"

**Where:**

- `doc_source/fleet-quotas.md`: "The size of the user data in a launch specification | 16 KB"

**Needs:** PEL-781

### EC2-C03: gp3 volume size: up to 16 TiB in the volume types table, up to 64 TiB on the gp3 page

**Expect:** Should flag. **Kind:** A sentence vs a table.

**General Purpose SSD volumes** now says a gp3 volume can be up to 64 TiB. The table in **Amazon EBS volume
types** says 1 GiB to 16 TiB. 64 TiB is the io2 Block Express limit, which makes this an easy mistake to make. The
table is hard to read here: the Markdown export merged cells, so the gp3 and gp2 columns share one size cell.

**Planted:**

- `doc_source/general-purpose.md`: "1 GiB to 16 TiB" changed to "1 GiB to 64 TiB" for gp3

**Where:**

- `doc_source/ebs-volume-types.md`: **Volume size** row

**Needs:** PEL-781, PEL-785

### EC2-C04: Snapshot tags: up to 50 in "Create Amazon EBS snapshots", up to 10 on Outposts

**Expect:** Should flag. **Kind:** Two procedures, one limit.

Both pages walk through creating a snapshot in the console and say how many tags you can add. **Create Amazon
EBS snapshots** says 50, twice. **Amazon EBS local snapshots on Outposts** now says 10. Nothing on the Outposts page
says the limit is different there.

**Planted:**

- `doc_source/snapshots-outposts.md`: "up to 50 tags" changed to "up to 10 tags"

**Where:**

- `doc_source/ebs-creating-snapshot.md`: "You can add up to 50 tags." (two procedures)

**Needs:** PEL-781, PEL-785

### EC2-F01: gp2 volume size: up to 16 TiB in the table, up to 16,384 GiB on the gp2 page

**Expect:** Must not flag. **Kind:** Same value in different units.

**General Purpose SSD volumes** now says a gp2 volume can be up to 16,384 GiB. The volume types table says
16 TiB. That's the same size, so Pelcrow must not flag it. Compare EC2-C02, where the units make the difference.

**Planted:**

- `doc_source/general-purpose.md`: "16 TiB" changed to "16,384 GiB" for gp2

**Where:**

- `doc_source/ebs-volume-types.md`: **Volume size** row

**Needs:** existing unit conversion

### EC2-F02: 2014 history: "General Purpose SSD volumes can range in size from 1 GiB to 1 TiB"

**Expect:** Must not flag. **Kind:** A dated history entry.

**Document history** records that in June 2014 General Purpose SSD volumes went up to 1 TiB. Today the limit
is 16 TiB. The history row is dated and describes the past, so it isn't a conflict.

**Where:**

- `doc_source/DocumentHistory.md`: row dated 16 June 2014

**Needs:** PEL-781 rule 8 (scope: version or date)

### EC2-F03: io2 sizes: up to 16 TiB, or up to 64 TiB with Block Express

**Expect:** Must not flag. **Kind:** A condition.

**Provisioned IOPS SSD volumes** says the volumes range from 4 GiB to 16 TiB, and a long list explains what
happens above 16 TiB on Block Express. The volume types table gives 64 TiB for io2 Block Express. Each value has its
own condition.

**Where:**

- `doc_source/provisioned-iops.md`: "can range in size from 4 GiB to 16 TiB"
- `doc_source/ebs-volume-types.md`: io2 Block Express column: 4 GiB - 64 TiB

**Needs:** PEL-785

### EC2-F04: "gp2 volumes smaller than 1 TiB ... can burst to 3,000 IOPS"

**Expect:** Must not flag. **Kind:** A threshold, not the limit.

1 TiB here is the size below which a gp2 volume can burst. It isn't the largest gp2 volume (16 TiB).

**Where:**

- `doc_source/general-purpose.md`: burst condition

**Needs:** PEL-785

### EC2-F05: Instance weight and price per unit hour in the Spot and EC2 Fleet walkthroughs

**Expect:** Must not flag. **Kind:** Example values.

The weighting walkthroughs give each instance type a weight and a price per unit hour for one example
company. These are columns of an example, not properties of the instance type, and different examples give the same
instance type different weights. E2, the latest fact-key scheme in the PEL-781 recall test, still flags these: it's a
known gap.

**Where:**

- `doc_source/instance-weighting-walkthrough.md`: Spot Fleet example
- `doc_source/ec2-fleet-instance-weighting-walkthrough.md`: EC2 Fleet example
- `doc_source/spot-instance-weighting.md`: another example

**Needs:** PEL-781 rule 4 (properties of a kind)

### EC2-S01: gp3 maximum IOPS: 16,000 on the gp3 page and in the volume types table

**Expect:** Should agree. **Kind:** Prose and table agree.

Both say a gp3 volume can have up to 16,000 IOPS. Pelcrow should hold them as one fact that agrees.

**Where:**

- `doc_source/general-purpose.md`: "up to a maximum of 16,000"
- `doc_source/ebs-volume-types.md`: **Max IOPS per volume** row

**Needs:** PEL-781, PEL-785

## Resetting

Every planted edit is listed in `demo-traps.json` with its `before` and `after` text. To remove the traps, put each `before` back, delete the new files listed under `newFiles`, and undo the map entries listed as plants.
