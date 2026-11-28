# Pull request history

This repo was originally a fork of https://github.com/D-TACQ/BOLODSP. Pull requests
#1–#7 were made on the fork (`khowarthCFS/BOLODSP`) before it was detached from
the fork network. Detaching removes PRs from GitHub, so their titles, metadata and
descriptions are preserved here. The "Original URL" links will stop working after
the detach.

Exported from GitHub on 2026-11-28.

---

## #1: Add knob for querying calibration results from /tmp/calibfit.log

- **Branch:** `khowarth/add-cal-knob`
- **Author:** khowarthCFS
- **Opened:** 2025-12-02
- **Merged:** 2025-12-02
- **Original URL:** https://github.com/khowarthCFS/BOLODSP/pull/1

### Description

Add script implementing a knob that queries calibration results.

Add symlinks to the BOLODSP package's init script making this knob visible.

---

## #2: use bolodsp.init to comment out acq400_teardown

- **Branch:** `khowarth/remove-acq400-teardown`
- **Author:** khowarthCFS
- **Opened:** 2025-12-02
- **Merged:** 2025-12-10
- **Original URL:** https://github.com/khowarthCFS/BOLODSP/pull/2

### Description

As per https://cfsenergy.atlassian.net/browse/SW-7316, the `acq400_teardown` command that runs within `run0` is unnecessary and causes occasional flakes. It's fine to comment it out.

Here's a link to the specific line we are commenting out: https://github.com/petermilne/ACQ420FMC/blob/main2/scripts/run0#L44

I'll just use the bolodsp.init script to do this.

> Note: Peter recommends patching it into /mnt/local/sysconfig/transient.init, so maybe that's a "better" place for it, but I'd like to keep things version-controlled and confined to one place as much as possible.

Also, improved the README with some versioning notes.

**Verification**

 Build the package and copy it over:

```
$ tar -czf 35-bolodsp-2512101102.tgz usr/
$ scp ./35-bolodsp-2512101102.tgz dtacq:/mnt/packages.opt
$ ssh dtacq
$ rm /mnt/packages/35-bolodsp-2510281805.tgz
$ cp /mnt/packages.opt/35-bolodsp-2512101102.tgz /mnt/packages
$ sync; sync; reboot
```

Wait a minute for the DTACQ to come back, then hop on and show that the command has been commented out:
```
$ ssh dtacq
$ cat /usr/local/bin/run0 | grep acq400_teardown
#acq400_teardown
```

All's well!

---

## #3: Add DAC_EXCITE_AMP reset to run_calibfit

- **Branch:** `khowarth/force-calibration-dac`
- **Author:** khowarthCFS
- **Opened:** 2026-05-21
- **Merged:** 2026-05-21
- **Original URL:** https://github.com/khowarthCFS/BOLODSP/pull/3

### Description

Modifies run_calibfit so that:
- DAC_EXCITE_AMP is always set to 3 (18V) during calibrations
- The old value is saved and reinstated after the calibration

**Verification:**

Manually set DAC_EXCITE_AMP=2:
```
acq2106_367> set.site 14 DAC_EXCITE_AMP=2
acq2106_367> get.site 14 DAC_EXCITE_AMP
2
```

Trigger a calibration, then watch logs in billboard:

<img width="709" height="234" alt="image" src="https://github.com/user-attachments/assets/50995117-6e9a-40e8-82a8-4ae9203c2c1c" />


<img width="709" height="234" alt="image" src="https://github.com/user-attachments/assets/13057073-bf49-44c8-bbf2-eae2d81fec46" />

The new prints show up as expected.

After calibration is finished, manually query DAC_EXCITE_AMP and show that it has returned to its old value of `2`:
```
acq2106_367> get.site 14 DAC_EXCITE_AMP
2
```

---

## #4: add missing "set.site" command

- **Branch:** `khowarth/fix-set-dac-typo`
- **Author:** khowarthCFS
- **Opened:** 2026-05-26
- **Merged:** 2026-05-26
- **Original URL:** https://github.com/khowarthCFS/BOLODSP/pull/4

### Description

I left this out on the previous PR.

Verified by manually watching scope while running calibration - we saw that the signal amplitude actually did change.

---

## #5: SW-14439: Remove calib parameter defaults

- **Branch:** `SW-14439-remove-calib-parameter-defaults`
- **Author:** khowarthCFS
- **Opened:** 2026-08-05
- **Merged:** 2026-08-05
- **Original URL:** https://github.com/khowarthCFS/BOLODSP/pull/5

### Description

Remove the auto-generated `bolo.sh` defaults for some calibration parameters. These parameters are now commanded by neutrino + committed in sparc_software, ref https://cfsenergy.atlassian.net/browse/SW-14439

---

## #6: SW-18299: Lower ports out of ephemeral range

- **Branch:** `SW-18299-update-ephemeral-range-ports`
- **Author:** khowarthCFS
- **Opened:** 2026-10-05
- **Merged:** 2026-10-05
- **Original URL:** https://github.com/khowarthCFS/BOLODSP/pull/6

### Description

See https://cfsenergy.atlassian.net/browse/SW-18299 and https://github.com/cfs-energy-internal/sparc_software/pull/11364

This PR creates a new package which offers the auto-calibration service on lower ports, outside of the ephemeral range.

Verification evidence is available on the sparc_software PR.

---

## #7: Merge upstream

- **Branch:** `khowarth/sync-upstream`
- **Author:** khowarthCFS
- **Opened:** 2026-11-28
- **Merged:** 2026-11-28
- **Original URL:** https://github.com/khowarthCFS/BOLODSP/pull/7

### Description

This PR brings this repo up to date with the remote https://github.com/D-TACQ/BOLODSP

This is done in advance of making this repo private and migrating to the cfs-energy-internal organization

After checking out this branch:
```
git merge upstream/master
```

and resolve conflicts

---

