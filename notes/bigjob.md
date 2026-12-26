# bigjob: a big VM on demand

A dedicated Nectar VM for large jobs, in ACE_eco_stats. Pick the size per job, keep a scratch
volume between jobs, and put lasting results on Source Cooperative.

Written 2026-12-26. The launch command has been dry-run only; the full sequence is not yet tested.

## Capacity (2026-12-26)

- Budget 32,000 SU, 2026-12-21 to 2027-12-21. `ecostats` and `relay` use about 14,900 a year,
  so about 17,000 SU are spare. Current figures: <https://mdsumner.github.io/su-watch/>
- Free quota: 215 of 256 cores, 492 of 640 GB memory. Shelved VMs still count against it.
- Volume quota: 2,048 GB, with 30 GB free until `jhub-user-data` (500 GB) is deleted.
- Quota doesn't guarantee that the Tasmanian node has 64 cores free at that moment.

| Flavor | Cores / memory | SU per hour | Hours from 17,000 SU |
|---|---|---|---|
| `c3.xlarge` | 16 / 32 GB | 0.694 | ~24,500 |
| `c3.xxlarge` | 32 / 64 GB | 1.388 | ~12,200 |
| `r3.xxlarge` (same as ecostats) | 32 / 128 GB | 1.668 | ~10,200 |
| `c3.3xlarge` | 64 / 128 GB | 2.775 | ~6,100 |

`c3` flavors get a larger CPU share per core than `r3`. A `c3.3xlarge` left on all year would use
about 24,300 SU, which is more than the spare budget.

## 1. Setup (each new terminal on ecostats)

```bash
cd ~/Git/nectar
source ~/.nec/ACE_eco_stats-openrc.sh < ~/.nec/pw
export OPENSTACK=~/venvs/openstack/bin/openstack
```

## 2. Free the volume space (once, can't be undone)

`jhub-user-data` isn't needed any more (decided 2026-12-26). Deleting it leaves 530 GB for new volumes.

```bash
$OPENSTACK volume delete jhub-user-data
```

## 3. First launch: choose a size, create the volume

```bash
SIZE=c3.3xlarge
recipes/launch.sh bigjob --key claude-test-key --flavor $SIZE \
  --az tasmania --new-volume 500 --python-full
```

Add `--dry-run` to see the command without creating anything. The launcher prints the IP address.
Allow 15-20 minutes for the build:

```bash
IP=<address it printed>
ssh -i ~/.nec/claude-test-key ubuntu@$IP tail -f /var/log/recipe-build.log
```

## 4. Scratch folder (once per volume)

The volume, `bigjob-home`, is mounted at `/mnt/data/home`. The VM's own disk is only 30 GB, so keep
job files on the volume.

```bash
ssh -i ~/.nec/claude-test-key ubuntu@$IP
sudo install -d -o ubuntu /mnt/data/home/scratch
```

In each new login, before starting work (use `tmux` for the jobs themselves):

```bash
export TMPDIR=/mnt/data/home/scratch
```

## 5. Source Cooperative

Read public data with GDAL:

```bash
export AWS_S3_ENDPOINT=data.source.coop AWS_VIRTUAL_HOSTING=FALSE AWS_NO_SIGN_REQUEST=YES
gdalinfo /vsis3/ACCOUNT/PRODUCT/file.tif
```

To write: `unset AWS_NO_SIGN_REQUEST`, then use `py/s3_sync.py` from `raad.virtualize`.

- GDAL can't write to it directly through `/vsis3/` (see the notes in `s3_sync.py`).
- Dashboard keys last one hour and include `AWS_SESSION_TOKEN`. Write results to scratch first,
  then upload with a fresh key.

## 6. When the job's done

**Default: delete the VM, keep the volume.** This ends the VM's hourly charge and frees its cores.
Anything outside `/mnt/data/home` is lost, including packages installed by hand.

```bash
$OPENSTACK server delete bigjob
```

**Next job, any size**, on the same volume (existing files are kept, never reformatted):

```bash
VOL=$($OPENSTACK volume show bigjob-home -f value -c id)
recipes/launch.sh bigjob --key claude-test-key --flavor c3.xxlarge \
  --az tasmania --volume $VOL --python-full
```

**Short pause at the same size:** shelve it. In our test on a small VM, shelving took about
10 minutes and unshelving about 2, and the disk and IP address were kept.

```bash
$OPENSTACK server shelve bigjob
$OPENSTACK server unshelve bigjob
$OPENSTACK server show bigjob -f value -c status    # must reach ACTIVE; if not, unshelve again
```

**Don't just shut it down:** a stopped or suspended VM is still charged. `jhub-server`, also a
`c3.3xlarge`, used about 8,100 SU that way.

## Not done yet

- [ ] Delete `jhub-user-data`
- [ ] First real run through these steps
- [ ] Idle auto-stop, run from ecostats, so a forgotten VM can't drain the budget
