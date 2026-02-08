# leconstorage-xfs

---

# Create a Disk Partition and Mount It on a Directory (XFS)

This guide explains how to create a **new disk partition**, format it with **XFS**, and mount it on a directory.

Example disk used: `/dev/nvme0n2`
Example mount point: `/data`

---

## 📌 Prerequisites

* Root or sudo access
* Unused disk or free space
* Linux system (RHEL / Rocky / Alma / CentOS / Ubuntu)

---

## 🔍 Step 1: Identify the Disk

List available disks and partitions.

```bash
lsblk
```

Confirm the target disk (example: `/dev/nvme0n2`) is available and not mounted.

---

## 🧱 Step 2: Create a Partition Using fdisk

Open the disk with `fdisk`.

```bash
sudo fdisk /dev/nvme0n2
```

Inside `fdisk`, enter the following:

```text
n        # create new partition
p        # primary partition
1        # partition number
<Enter>  # default start sector
<Enter>  # default end sector (use full space)
w        # write changes and exit
```

---

## 🔁 Step 3: Reload Partition Table

Make the kernel aware of the new partition.

```bash
sudo partprobe
```

Verify:

```bash
lsblk
```

You should see:

```
nvme0n2p1
```

---

## 🗂 Step 4: Create XFS Filesystem

Format the partition with XFS.

```bash
sudo mkfs.xfs -f /dev/nvme0n2p1
```

---

## 📁 Step 5: Create Mount Directory

Create the directory where the partition will be mounted.

```bash
sudo mkdir /data
```

---

## 🔗 Step 6: Mount the Partition

Mount the XFS filesystem to the directory.

```bash
sudo mount /dev/nvme0n2p1 /data
```

---

## ✅ Step 7: Verify Mount

Confirm the filesystem is mounted.

```bash
df -h | grep /data
lsblk --fs
```

You should see `/data` mounted with filesystem type `xfs`.

---

## 🔁 Step 8: Make Mount Persistent (Optional but Recommended)

Get the partition UUID.

```bash
blkid /dev/nvme0n2p1
```

Edit `/etc/fstab`:

```bash
sudo nano /etc/fstab
```

Add:

```text
UUID=<uuid-value>   /data   xfs   defaults   0   0
```

Test safely:

```bash
sudo mount -a
```

---

## 🧠 Notes

* XFS does not use `fsck` at boot
* `0 0` is correct for XFS in `/etc/fstab`
* UUIDs are preferred over device names

---

## 🏁 Summary

✔ Disk partition created
✔ XFS filesystem formatted
✔ Mounted on directory
✔ Persistent across reboot

This setup is suitable for **data disks, application storage, and production servers**.

---

