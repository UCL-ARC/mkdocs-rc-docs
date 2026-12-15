---
layout: docs
---

# Status of machines

This page outlines that status of each of the machines managed by the Research Computing team at UCL. We endeavour to keep this page as up-to-date as possible but there might be some delay. Also there are spontaneous errors that we have to deal with (i.e. high load on login nodes) but feel free to report them to rc-support@ucl.ac.uk. Finally, details of our planned outages can be found [here](https://www.rc.ucl.ac.uk/docs/Planned_Outages/).  

### Myriad

  - 2023-03-06 - Myriad's filesystem is getting full again, which will impact performance. If you are 
    able, please consider backing up and deleting any files that you aren't actively using for your 
    research for the time being.
    
    You can check your quota and see how much space you are using on Myriad with the `lquota` command, 
    and you can see which directories are taking the most space using the `du` command, which can also 
    be run in specific directories. You can tell `du` to only output details of the first level of 
    directory sizes with the `--max-depth=1` option.
    
    Jobs are still running for the moment, but if the filesystem keeps getting fuller we may need to 
    stop new jobs running until usage is brought down again.

  - 2023-07-31 12:30 - Myriad's filesystem is currently being very slow because we have two failed 
    drives in the Object Store Target storage. One drive has fully failed and the volume is under 
    reconstruction. The other has been detected as failing soon and is being copied to a spare, but
    this is happening slowly, likely because the disk is failing.

    They are in separate volumes so there isn't a risk there, but it can take some time for 
    reconstruction to complete and this will make the filesystem sluggish. This will affect you 
    accessing files on the login nodes, and also your jobs reading or writing to files on Scratch 
    or home, and accessing our centrally-installed software. (It won't affect writing to `$TMPDIR`,
    the local hard disk on the compute node).

    Once the reconstruction is complete, performance should return to normal. This could take most 
    of the day and potentially continue into tomorrow.

  - 2023-08-01 11:00 - We have had a report of another impending disk failure in the same volume as
    the first failed disk, which puts data at risk. The volume reconstruction is still in progress 
    and expected to take another 30-odd hours. (The second copy to spare has completed).

    We have stopped Myriad from running jobs to reduce load on the filesystem while the 
    reconstruction completes, so no new jobs will start for the time being. We'll keep you updated 
    if anything changes.

  - 2023-08-03 10:30 - We have another estimated 18 hours of volume reconstruction to go, so we are
    leaving jobs off today. On Friday morning we will check on the status of everything and 
    hopefully be able to re-enable jobs then if all is well.

  - 2023-08-04 10:00 - The reconstruction is complete and we have re-enabled jobs on Myriad.

  - 2023-11-23 14:00 - We need to stop new jobs running on Myriad while its filesystem recovers.

    This means that jobs that are already running will keep running, but new jobs will not start 
    until we enable them again. The filesystem is likely to be slower than usual. You can still log 
    in and access your files.

    This is because we've just had two disks fail in the same area of Myriad's filesystem and the 
    draining of jobs is to reduce usage of the filesystem while it rebuilds onto spare disks.

    The current estimated time for the disk rebuild is 35 hours (but these estimates can be 
    inaccurate).

    We will update you when new jobs can start running again.

  - 2023-11-24 09:45 - **Myriad filesystem is down.** 

    I'm afraid Myriad's filesystem is currently down. You will not be able to log in and jobs are 
    stopped.

    A third disk failed in the same area as the last two and we started getting errors that some 
    areas were unreadable and reconstruction failed. We need to get this area reconstructed so are 
    in contact with our vendors.

    **Detail**

    Our parallel filesystem is Lustre. It has Object Storage Targets that run on the Object 
    Storage Servers. Data gets striped across these so one file will have pieces in multiple 
    different locations, and there is a metadata server that keeps track of what is where. One of 
    the Object Storage Targets has lost three disks, is unreadable and is what needs to be 
    reconstructed. While it is unavailable, the filesystem does not work. We will also have some 
    amount of damaged files which have pieces that are unreadable.

    If the reconstruction succeeds, we will then need to clear out the unreadable sectors. Then we 
    will be able to start checking how much damage there is to the filesystem.

    This is all going to take some time. We will update you again on Monday by midday, but there 
    may be no new information by then.

    I'm sorry about this, we don't know right now how long an interruption this will cause to 
    service, or how much data we may have lost.

    Please send any queries to rc-support@ucl.ac.uk 

  - 2023-11-27 12:10 - There is not much of an update on Myriad's filesystem yet - we've been in 
    contact with our vendors, have done some things they asked us to (reseating hardware) and are 
    waiting for their next update.

    In the meantime, we are starting to copy the backup of home that we have from the backup system
    where it is very slow to access to somewhere faster to access, should we need to recover files 
    from it on to Myriad.

    We received a question about backups - the last successful backup for Myriad home directories 
    ran from Nov 20 23:46 until Nov 22 03:48. Data before that interval should be backed up. Data 
    after that is not. Data created or changed during it may be backed up, it depends on which 
    users it was doing when.

    (Ideally we would be backing up every night, but as you can see the backup takes longer than a 
    day to complete, and then the next one begins. The next backup had started on Nov 22 at 08:00 
    but did not complete before the disk failures).

  - 2023-11-29 11:30 Today's Myriad filesystem update:

    * We are continuing to meet with our vendor and have sent them more data to analyse.

    * We are going to copy over the failed section of filesystem to a new area, with some data 
      loss, so we end up with a working volume that we can use to bring the whole filesystem back 
      up.

    * The copy of data from our backup location to easier access location is ongoing (we have 
      48TiB of home directories consisting of 219M items, currently copied ~~15TiB~~ 7.5TiB and 27M 
      items).

    Date of next update: Monday 4 Dec by midday.

    Myriad will definitely not be back up this week, and likely to not be back up next week - but 
    we'll update you on that. The data copying all takes a lot of time, and once it is there, we 
    need to run filesystem checks on it which also take time.

  - 2023-12-04 12:30 - The data copying is continuing.

    * The copy of the failed section of filesystem to a new area is at 33% done, expected to take 
      4.5 days more.

    * The copy of home directories from our backup location to easier access location is at 
      ~~44TiB~~ 22TiB (GPFS was reporting twice the real disk usage) 
      and 86M items out of 48TiB and 219M. It is hard to predict how long that may take, as the 
      number of items is the bottleneck. It has been going through usernames in alphabetical order 
      and has reached those starting "ucbe".

    If the first of these copies completes successfully, we will then need to go through a 
    filesystem check. This will also take possibly a week or more - it is difficult to predict 
    right now. If this recovery continues as it has been and completes successfully, it looks like 
    we may have lost a relatively small proportion of data - but we cannot guarantee that at this 
    stage, and the copy has not completed.

    So at present we expect to be down at least all of this week, and all of next week - and 
    possibly into the week of the 18th before UCL's Christmas closing on the 22nd.

    I'm sorry about this - with these amounts of data and numbers of files, it gets difficult to 
    predict how long any of these operations will take.

    We've had a couple of questions about whether there is any way people can get their data from 
    Myriad - until the filesystem is reconstructed and brought back up, we cannot see separate 
    files or directories on Myriad.

  - 2023-12-12 15:00 - First data copy complete.

    * The copy of the failed section of filesystem has completed and is showing at 99.92% rescued, 
      leaving around 75GB of data as not recoverable. (At present we don't know what this data is -
      it could be from all of home, Scratch, shared spaces and our application install area).

    * The copy of home directories from our backup location to easier access location is still 
      going, currently at 42.5TiB and 166M items out of 48TiB and 219M. My earlier reports had 
      doubled the amount we had successfully copied, so when I said 44TiB previously, that was only
      22TiB. (Corrected in this page). This is progressing slowly and has stalled a couple of times.

    We next need to bring the filesystem up so we can start running checks and see what files are 
    damaged and missing. We will be discussing our next steps to do this with our vendor. 

    I intend to send another update this week, before the end of Friday. 

  - 2023-12-15 17:20 - No news, Christmas closing.
    
    No news, I'm afraid. It is looking like Myriad's filesystem will definitely remain down over 
    Christmas.

    * Our vendors are investigating filesystem logs.

    * The copy of home directories from our backup location to easier access location appears to 
      have finished the copying stage but was still doing some cleanup earlier today.

    UCL is closed for Christmas from the afternoon of Friday 22 December until 9am on Tuesday 2 
    January. Any tickets received during this time will be looked at on our return.

    We will send an update next week before UCL closes.

  - 2023-12-18 15:30 - Home directories from backup available

    We have restored Myriad HOME directories only (no Scratch, Projects or
    Apps) from the most recent back up which ran from:
 
    Monday Nov 20 23:46 to Wednesday Nov 22 03:48
 
    They are mounted READ ONLY on the Myriad login nodes so you can login
    to check what files are missing or need updating and scp results etc
    back to your local computer. We apologize for the delay in making this
    data available, unfortunately the restore process was only finished during
    the weekend.
 
    Work on restoring more data (i.e. HOME from after the backup, as well
    as Scratch and Projects) is still in progress.
 
    It is currently not possible to run jobs.
 
    We still don't expect Myriad to be restored to service before the
    Christmas and New Year UCL closure.
 
    UCL is closed for Christmas from the afternoon of Friday 22 December until 9am on Tuesday 2 
    January. Any tickets received during this time will be looked at on our return.

  - 2023-12-22 15:00 - A final Myriad update before UCL closes for the Christmas and New Year break.
 
    The copy of rescued data back onto the re-initialised volume completed this morning (Friday 
    22nd). We are now running filesystem checks. Myriad will remain down during the Christmas and 
    New Year closure apart from the read only HOME directories as detailed previously.

  - 2024-01-05 16:50 - An update on the status of Myriad before the weekend

    We wanted to give you a quick update on the progress with Myriad before the weekend as we 
    know several of you are asking for one.
 
    We are meeting on Monday morning to consider options for returning the live filestore 
    including Apps, HOME, Scratch and projects to service. We should have some rough timescale we 
    can give you later on Monday.
 
    Currently a scan is running to discover which files existed either wholly or in part on the 
    failed volume. So far this has discovered around 60M files, and the scan is about halfway. This 
    will carry on running over the weekend. Unfortunately, there is likely to be significant data 
    loss from your Scratch directories.
 
    We will send another update later on Monday.

  - 2024-01-08 17:50 - Myriad update (Monday)
 
    We met this morning to discuss options for returning the live filestore including Apps, HOME, 
    Scratch and projects to service. Tentatively we hope to be able to allow you access to your 
    HOME, Scratch and projects by the end of this week.
 
    The scan to discover which files existed either wholly or in part on the failed volume has 
    completed and found about 70M files which is around 9.1% of the files on Myriad. We are 
    planning to put files in your HOME directory:
 
    One listing the missing files from your HOME directory.
 
    One listing the missing files from your Scratch directory.
 
    There are also missing files in projects so if you own a project we will give you a list of 
    these too.

  - 2024-01-11 12:30 - Jobs on Myriad

    We've had questions from you about when jobs will be able to restart. We were able to assess 
    the damage to our software stack yesterday and most of the centrally installed applications 
    are affected by missing files and need to be copied over from other clusters or reinstalled.

    We're going to begin by copying over what we can from other systems. We'll be looking at the 
    results of this first step and seeing how much is still missing after it and how fundamental 
    those packages are. 

    It would be possible for us to enable jobs before the whole stack was reinstalled, but we need 
    enough there for you to be able to carry out useful work. We should have a much better idea of 
    what is still missing by Monday and our plans for reinstating it. I would rather lean towards 
    giving you access sooner with only the most commonly-used software available rather than 
    waiting for longer.

    We're on schedule for giving you access to your files by the end of this week.

    New user accounts will start being created again once jobs are re-enabled.

    I'll also be sending an update in the next few days about our future filesystem plans and 
    mitigations we were working on before this happened.

#### Check lists of damaged files on Myriad

  - 2024-01-12 14:00 Myriad: filesystem access restored, jobs tentatively expected for Monday

    We've restored read-write access to Myriad's filesystem, and you will be able to log in and 
    see all your directories again. Here's some detail about how you can identify which of your 
    files were damaged.

    **Your data on Myriad**

    During the incident all files that resided at least partially on OST00 have been lost. 
    In total these are 70M files (out of a filesystem total of 991M).

    We restored files in `/lustre/home` from the latest backup where available. Data that was 
    created while the backup was running or afterwards had no backup and could not be restored. 
    For the time being, we will keep the latest backup available read-only in the directory 
    `/lustre-backup`.

    Files in `/lustre/scratch` and `/lustre/projects` were not backed up, as a matter of policy. 
    All OST00 files from these directories have been lost.

    Where files were lost but still showing up in directory listings, we have removed ("unlinked") 
    them so it doesn't appear that they are still there when they are not.

    For a tiny fraction of the lost files (0.03%), there is still some file data accessible, but 
    most of these files are damaged (e.g. truncated or partially filled with zeroes). For some 
    users these damaged files might still contain useful information, so we have left these files 
    untouched.

    The following files have been placed into your home directory:

     - OST00-FILES-HOME-restored.txt
         - A list of your home directory files that resided on OST00 and that were successfully 
         restored from backup.

     - OST00-FILES-HOME-failed.txt
         - A list of your home directory files that resided on OST00 and that could not be restored 
           from backup, including one of the following messages:
         - "no backup, stale directory entry, unlinked" - There was no backup for this file, and we 
           removed the stale directory entry.
         - "target file exists, potentially corrupt, leaving untouched" - Original file data is still 
           accessible, but likely damaged or corrupt. Feel free to delete these files if there's no 
           useful data in there.

     - OST00-FILES-SCRATCH.txt
         - A list of your Scratch directory files that resided on OST00, including one of the 
           following messages (similar to the above):
         - "stale directory entry, unlinked"
         - "file exists, potentially corrupt, leaving untouched"

    For projects, the following file has been placed in the project root directory:

     - OST00-FILES-PROJECTS.txt
         - A list of project files that resided on OST00, including one of the following messages:
         - "stale directory entry, unlinked"
         - "file exists, potentially corrupt, leaving untouched"

    A very few users had newline characters (`\n`) in their filenames: in this case in the above 
    .txt files the `\n` has been replaced by the string `__NEWLINE__`, and an additional .bin file 
    has been placed alongside the .txt file, containing the list of original filenames terminated 
    by null bytes (and not including the messages).

    These OST00-FILES-* files are owned by root, so that they don't use up any of your quota. 
    You can still rename, move, or delete these files.

    **Jobs**

    We're currently running a Lustre filesystem check in the background. Provided it does not throw 
    up any serious problems, we expect to be able to re-enable jobs during Monday. We'll be putting
    user holds on all the jobs so you can check that the files and applications they are trying to 
    use exist before allowing them to be scheduled. They will show in status `hqw` in qstat.

    Once you have made sure they are ok, you will be able to use `qrls` followed by a job ID to 
    release that job, or `qrls all` to release all your jobs. They will then be in status `qw` and 
    queue as normal. (Array jobs will have the first task in status `qw` and the rest in `hqw` - 
    this is normal). If you want to delete the jobs instead, use `qdel` followed by the job ID.

    **Software**

    We have successfully restored the vast majority of Myriad's software stack. I'll send a final 
    update when we re-enable jobs, but at present I expect the missing applications to be:
 
     - ABAQUS 2017
     - ANSYS (all versions)
     - STAR-CCM+ (all versions)
     - STAR-CD (all versions)

    These are all licensed applications that are best reinstalled from their original media, so 
    we'll be working through those, starting with the most recent version we had.

    Please send any queries to rc-support@ucl.ac.uk. If you've asked us for account deletions, we 
    will be starting those next week, along with new user account creations.

  - 2024-01-15 16:00 - Myriad jobs enabled

    We have now allowed jobs to start on Myriad. 

    We have reinstalled ABAQUS 2017, ANSYS 2023.R1, STAR-CCM+ 14.06.013 and STAR-CD 4.28.050. The 
    older versions of these applications are still missing at the moment.

    Your jobs that were still in the queue from before have user holds on them and show in status 
    `hqw` in qstat.

    Once you have made sure the files and applications the jobs are using are present and correct, 
    you will be able to use `qrls` followed by a job ID to release that job, or `qrls all` to 
    release all your jobs. They will then be in status `qw` and queue as normal. (Array jobs will 
    have the first task in status `qw` and the rest in `hqw` - this is normal). If you want to 
    delete the jobs instead, use `qdel` followed by the job ID.

    User deletions and new user creations are underway. We'll need to check that the 
    synchronisation to the mailing list is working correctly and people are being added and removed
    as appropriate.

#### Action required - compression or removal of data

  - 2024-10-18 13:55 - **Action required: compression or removal of data on Myriad**

    Myriad's filesystem is too full, so we need everyone to check what data they are keeping on the 
    cluster and to remove data they are not currently using. To perform effectively, the filesystem 
    needs a significant portion of empty space. As it gets fuller, performance begins to get worse 
    and then stability also decreases. 

    The filesystem is at 70% full, and we will need to stop jobs running when it reaches 75%. (1% of 
    the filesystem is 19.4 TiB).

    Keeping data unnecessarily on the system affects everyone's ability to run jobs.

    We will also be contacting those of you with large amounts of data separately.

    **How to check usage and compress data**

    You can check your quota and see how much space you are using on Myriad with the lquota command, 
    and you can see which directories are taking the most space using `du -h` which can also be run 
    in specific directories. You can tell du to only output details of the first level of directory 
    sizes with the `--max-depth=1` option.

    If you cannot remove your data from the cluster, please consider whether you can archive and 
    compress any of it for the time being.

    Example to tar up and gzip compress a directory:

    - `tar -czvf /home/username/Scratch/myarchive.tar.gz /home/username/Scratch/work_data` 
      will (c)reate a g(z)ipped archive (v)erbosely in the specified (f)ilename location. The 
      contents will be everything in this user's `work_data` directory.

    You can request bzip2 compression instead with `-j` or `--bzip2` and `xz` compression with `-J` 
    or `--xz`. These will give you better compression than gzip, with xz generally being the most 
    compressed.

    If you are compressing an individual file rather than a directory, you can use the `gzip`, 
    `bzip2` and `xz` commands on their own without tar.

    (Have a look at `man tar` or gzip, bzip2 and xz for the manual page details - they also contain 
    the names of the uncompress commands).

    If you are transferring data to Windows and want to uncompress the data there, 7-zip can open 
    all of these formats. Or you can create your archives using the `zip` command.

    **Quota policies**

    We are going to be adjusting the policies for granting Scratch quota increases - the CRAG will 
    be granting them for shorter periods of time and will not be as easily re-granting increases at 
    the end of that time period. We will have a process for what happens when a quota increase 
    expires, including notifications to you. You will be asked to consider your plans for what to 
    do with the data when the quota increase expires at the time of requesting one.

    We are also going to be setting up annual account reapplications again, so we can identify 
    users who are no longer using the system and activate our account deletion policies.

    This is to prevent the current situation where new users to the system cannot get relatively 
    small and short term quota increases necessary for their work because increases granted in the 
    past are still using the space.

    **ARC Cluster File System (ACFS)**

    Timelines for access to the ARC Cluster Filesystem (ACFS) from Myriad are currently being 
    considered. There is some info about the ACFS at 
    [ARC Cluster File System](https://www.rc.ucl.ac.uk/docs/Background/Data_Storage/#arc-cluster-file-system-acfs) 

    The ACFS once available from Myriad will give you 1T in total of backed-up data (and your home 
    directories will no longer be backed up). For those of you with larger Scratch quota increases, 
    you will still need to consider what you will do with the bulk of your data. 

    **Info**

    We recently added some pages to our documentation which may be relevant:

    - [Parallel Filesystems](https://www.rc.ucl.ac.uk/docs/Background/Parallel_Filesystems/) includes 
      sections on working effectively with parallel filesystems and tips for use.
    - [Data Storage](https://www.rc.ucl.ac.uk/docs/Background/Data_Storage/) - what storage locations exist.
    - [Data Management](https://www.rc.ucl.ac.uk/docs/Data_Management/) - checking quotas, transferring 
      data to other users, requesting data from those who have left.

    Please email rc-support@ucl.ac.uk with any queries or raise a request about Myriad via 
    [UCL MyServices](https://myservices.ucl.ac.uk/). If you are no longer using the cluster and 
    wish to be removed from this mailing list, please also contact us and say we can delete your account.

  - 2024-10-25 18:20 - Filesystem issues on Myriad

    We have been having some filesystem issues since around 16:50.

    One of the servers that is part of the filesystem kept crashing, we had a failover and then the new 
    active one crashed as well. This will be preventing logins and jobs will have failed.

    Depending on what is happening, we may not be able to sort this out until Monday and if access is 
    restored it may be unstable throughout the weekend.

  - 2024-10-28 10:20 - Filesystem recovered

    The filesystem recovered on Friday evening and was running ok over the weekend. 

    While it was down, it is likely that many running jobs failed with I/O errors. There will also be 
    numbers of them in state `dr` which we need to reboot the nodes to clear.

    At the moment we're still seeing some leftover activity in the logs but there don't appear to be any 
    active problems.

  - 2024-11-12 17:20 - **Myriad filesystem and refresh news; ACFS available now**

    **The ARC Cluster File System (ACFS) is now available on Myriad.**

    The ARC Cluster File System (ACFS) is ARC's centralised storage system that will be available from 
    multiple ARC systems. If you also have a Kathleen account and already put some data in the ACFS, you 
    will now be able to see that data on Myriad too.

    It is the backed-up location for data which you wish to keep.

    The ACFS is available read-write on the login nodes but read-only on the compute nodes. This means 
    that your jobs can read from it, but not write to it, and it is intended that you copy data onto it 
    after deciding which outputs from your jobs are important to keep.

    * Location: `/acfs/users/<username>`
    * Also at: `/home/<username>/ACFS` (a shortcut or symbolic link to the first location).
    * Backed up daily.
    * 1T quota - no quota increases available on ACFS at present.
    * Check your ACFS quota with `aquota`.

    The ACFS has dual locations for resilience, and as a result commands like `du -h` or `ls -alsh` will 
    report filesizes on it as being twice what they really are. The `aquota` command will show you real 
    usage and quota.

    * [Data Storage - ACFS](Background/Data_Storage.md#arc-cluster-file-system-acfs)
    * [Data Management - ACFS quotas](Data_Management.md#acfs-quotas)

    **Until Myriad's filesystem is replaced, your home will continue to be backed up.** After the new 
    filesystem is available, only the ACFS will be backed up.

    Please move some of your current data to the ACFS to reduce the usage on Myriad's Scratch.

    **Myriad refresh and new filesystem**

    The Myriad refresh is going ahead, and we will be adding some new compute nodes to Myriad as well 
    as replacing the filesystem, networking and admin nodes.

    We expect the new filesystem to go live during March 2025. Prior to that, we will be conducting 
    setup, tuning and testing behind the scenes. (We expect the hardware to arrive in December or first 
    week of January depending on delivery windows).

    We expect the new compute nodes to also go live during March 2025 - they will be purchased and 
    arrive later than the filesystem, but their testing period should coincide.

    The new filesystem will be GPFS. The new compute nodes will be AMD EPYC 64 core, ~750G RAM, with 
    ~950G local disk for tmpfs. Some of the oldest nodes will be removed (eg types H, I, J which are 
    nodes named node-h, node-i, node-j).

    Timescales are based on our current knowledge and best estimates!

    There will be many software changes as part of this refresh as well - we will be updating the 
    operating system, changing the scheduler to Slurm and refreshing the software stack. More details 
    nearer the time.

    **Action required - compression or removal of data**

    Myriad's filesystem is still at 70% full and we need to stop jobs at 75% full. Please continue to 
    look at [our previous message with full info](#action-required-compression-or-removal-of-data) and 
    move data to the ACFS, off-cluster, or compress it if possible.

  - 2025-02-10 - **OS, software stack, scheduler and hardware update news**

    This is to keep you informed about upcoming changes to Myriad.

    **Live now:**

    * Research Data Storage Service mount point on login nodes
    * Open OnDemand pilot access available on request until OS upgrade

    If you have an RDSS project, you can now access that read-write on the Myriad login nodes at `/rdss`. 
    There are subdirectories `rd00`, `rd01` that contain projects with names beginning 
    `ritd-ag-project-rd00` or `ritd-ag-project-rd01` and so on. You cannot access it from the compute 
    nodes. You should `cp` or `rsync` data to your home, Scratch or the ACFS via the login nodes before 
    doing any computation using the data.

    If you want to access our [Open OnDemand pilot](https://www.rc.ucl.ac.uk/docs/Supplementary/OnDemand/) 
    for a remote desktop, Jupyter Notebooks or RStudio, contact rc-support@ucl.ac.uk and we will give you 
    access. Please fill in the feedback survey if you use it. This will be used to prioritise whether we 
    redo the work to set it up after the OS upgrade or concentrate on other improvements.

    **Incoming:**

    * OS upgrade to RHEL 9.5
    * Scheduler move to Slurm
    * New software via Spack
    * Alteration to hardware refresh schedule

    We will be moving to RHEL 9.5 as our operating system and Slurm as our new scheduler. The new 
    filesystem below will be available before this is rolled out on Myriad.

    If you have access to paid priority time on Myriad, we will stop using Gold for this and use Slurm 
    mechanisms for priority allocations instead. You will receive the equivalent resource.

    Our user documentation will be updated with examples of Slurm jobscripts instead of the SGE ones we 
    currently have. Slurm uses `srun` and `sbatch` commands instead of `qsub`, if you have come across 
    those in other software documentation.

    The OS upgrade should allow you to run more recent binaries that currently give errors about GLIBC 
    being too old. System tools will be newer and may look a little different.

    We are also creating a new small software stack built with Spack. This will available to you to test 
    before the OS upgrade, then rebuilt again after it, so it will change slightly in the meantime. Do 
    let us know if applications you use in it are missing options we currently have or not working as 
    you expect. 

    Most of the existing software stack will be reinstalled for the new OS. We are looking to remove 
    some of the oldest installs and modules that are not being used in jobs. We then intend to prune 
    this further over time and add newer versions into the Spack stack.

    **Alteration to hardware refresh schedule**

    The oldest nodetypes (H,I,J) in Myriad have been drained of jobs as planned and are being removed 
    to make space in the racks.

    The new Myriad filesystem is in place, undergoing its final testing period and we should have 
    information on 24 Feb for timescales when you can expect to begin using it.

    We are still adding new hardware to Myriad for general use, but it will not be added in March/April 
    as previously stated. Instead, we will be replacing all Myriad's network hardware first, and then 
    getting the new standard compute nodes in the next UCL financial year after August 2025. The specs 
    for the new compute nodes are:

    * AMD EPYC 9554P 64C 360W 3.1GHz (64 cores)
    * 768G RAM
    * 2x 480GB M.2 7450 PRO NVMe SSD (960G local disk)

    Note, this does not affect timelines for any paid nodes and those can still go in before this. It 
    is to split the purchase over financial years rather than any issue with hardware supply times.

    There is some additional hardware that we may be able to make available to increase general use 
    Myriad capacity in the intervening period. The details need working out and that will take a few 
    months. The OS and scheduler upgrade will need to happen first.

    **Maintenance day Tues 11 Feb**

    The nodes are being drained for a system config change this maintenance day - they'll be rebooted 
    and jobs restarted after each is updated. There will also be a reboot of switches in the ACFS that 
    will cause the ACFS mount on Myriad to hang for a period during the day. This is listed at 
    [Planned Outages](https://www.rc.ucl.ac.uk/docs/Planned_Outages/ )

    **Documentation links**

    The SSL certificate for www.rc.ucl.ac.uk is due to expire at midnight on 12 Feb. We're getting a 
    new one but there might be a gap if it can't be renewed in time. If that happens your browser may 
    prevent you accessing that link because the certificate is expired.

    * [mkdocs-rc-docs on Github](https://github-pages.arc.ucl.ac.uk/mkdocs-rc-docs/) will work

    If there is a gap when the certificate expires we'll update the links in the message you see when 
    you log in to the cluster, but if you are using an existing link or bookmark for www.rc.ucl.ac.uk 
    at that point you will get an error or warning about the expired certificate.

    (This did not happen, the certificate was renewed in time).


    2025-03-05 - **Myriad new filesystem update**

    The Myriad new filesystem is going to have a system update before we put it into production - the 
    new version fixes a number of security vulnerabilities, and it will be less disruptive to your 
    jobs if we do this before you have access to it. We also have some minor hardware issues that have 
    failed deployment checks that we are getting resolved with our vendors.

    We're currently expecting to be able to give you access to the new filesystem around **31 March**, 
    assuming all goes well with the above updates and the remaining snagging issues.

    **What will happen?**

    When the new filesystem goes live, you'll log in and will see a new empty home and Scratch. Your 
    old home and Scratch will be available read-only at `/old_lustre/home/username` and 
    `/old_lustre/scratch/username`. You'll be able to copy or rsync data out of it to the new 
    filesystem, to the ACFS or archive it elsewhere. You will not be able to modify or delete the data 
    in `/old_lustre`.

    Your new home directory will not be backed up. The ACFS will remain as your backed-up location.

    `/old_lustre` will remain available for three months after the new filesystem go-live date and will 
    then be removed. 

    All jobs will be held in the queue and you'll be able to remove the holds yourself when the data 
    they need is in the right place on the new filesystem.

    Information on how best to do the data moving will be sent nearer the time and added to the documentation.

    **Quota expiry on the new filesystem**

    For the new filesystem we will be updating our policy on what happens when increased quotas expire 
    and are not renewed. This will involve moving your user data off Myriad's filesystem to another 
    location temporarily, and then deletion of it on specified timescales. This is to avoid the new 
    filesystem filling up with data which is no longer being worked on and to allow those of you who are 
    actively using an increased quota to be able to have the space you need.

    Myriad's filesystem is not a long-term data store - if you are using the data in your jobs, that is 
    fine. If you are no longer using Myriad to do computations on the data, it shouldn't be left on 
    Myriad's filesystem.

    You will receive multiple notifications before and after your quota expires if this is happening.

    Further details on this to come. A similar process will take place when your Myriad user account 
    expires.

#### Myriad new filesystem

  - 2025-03-31 - **Myriad new filesystem on Mon 7 April**

    We are replacing Myriad's filesystem with the new one on Monday 7 April.

    From 9am there will be a maintenance period when you will not be able to log in while we switch over to the new filesystem and do final checks. We expect to give you access again later during the 7 April, but if it takes longer you may not have access until Tues 8 April.

    Only the data on ACFS will be backed up. Please note that the data on the new filesystem will not be backed up, 
    not even data under `/home`.

    **After the maintenance, you will have the following storage locations:**
 
    - `/home/username`: your new home directory on the new filesystem; not backed up
    - `/home/username/Scratch`: we are keeping this as a directory in your home for convenience. It is now part of the same space with the same rules and quota as the rest of your home directory, still not backed up.
    - `/home/username/oldhome`: a symbolic link to `/old_lustre/home/username`, your old home directory on the old filesystem; read-only (no changes to data possible)
    - `/home/username/oldscratch`: a symbolic link to `/old_lustre/scratch/username`, your old scratch directory on the old filesystem; read-only (no changes to data possible)
    - `/home/username/ACFS`: a symbolic link to your ACFS space where you can put data you want to be backed up; unaffected by this change

    **Quotas**

    You will have one quota of 1T on Myriad for your home by default. If you applied for a quota increase or renewal after 15 Feb 2025 we will set this quota on the new filesystem for you (also if you already applied for the increase specifically for the new filesystem). If you had a quota increase from before 15 Feb, it will not be recreated on the new filesystem straight away and you will need to apply for it again.

    **New terms for quota increases and when data is deleted**

    If you have a Myriad quota increase, it will have an expiry date, maximum of one year after application. You will be sent a reminder one month before your quota expires, and then reminders at two weeks, one week, expiry day, two weeks after, one month after. One month after a quota has expired, if you have not contacted us, we will move all the contents of your Myriad home and Scratch into another location. We will keep your data there for two months further to give you longer to contact us to reapply for quota or retrieve the data and will then delete all of it. Please consider this at the time of applying for your quota increase, especially if you expect to be away from UCL for a period of time.

    This is to prevent Myriad's filesystem from filling up from large quota increases that expire and are not removed. 
    If you are in contact with us and reapplying for your quota increases, this should allow us to keep granting them 
    to you. 

    **What you need to do**

    **Step 1: Move your data**

    After we tell you the new filesystem is available and you can log in, you will need to log in using your UCL 
    password, as any ssh keys you might have set up will not be there on the new filesystem. You can then copy your 
    `.ssh` directory from `/old_lustre/home/username` to your new home.

    Commands you may wish to use for copying:

    - Copy your old .ssh directory into your new home (~) recursively and preserve permissions:
        - `cp -rp ~/oldhome/.ssh ~`  
    - Use rsync archive mode (recursively copy directories, copy symlinks without resolving, and preserve permissions, ownership and modification times) to copy your old .ssh directory into your new home. The `--safe-links` option tells it to ignore any symbolic links that point outside the copied tree and any symlinks that are absolute paths:
        - `rsync --safelinks -r -a ~/oldhome/.ssh ~` 

    Copy only works locally, so you can use it for any filesystems that are directly mounted on Myriad (old_lustre, ACFS, RDSS, new filesystem). Rsync can be used locally or between remote systems as well. It can also resume incomplete copies by running again and doesn't re-copy data that you have already copied if your transfer gets interrupted for any reason.

    You will need to copy your data off old_lustre onto the new filesystem, or the ACFS, or the RDSS if you have a project, or onto other external systems if you want to keep it for future reference.

    If you have large amounts of data (particularly many small files) that you are intending to archive elsewhere, consider creating tar archives straight away instead of copying data recursively first.

    - `tar -czvf /home/username/Scratch/myarchive.tar.gz /old_lustre/home/username/data` will (c)reate a g(z)ipped archive (v)erbosely in the specified (f)ilename location on the new filesystem. The contents will be everything in this user's old "data" directory.

    **Step 2: release your jobs**

    All your jobs will be in held status (`hqw`) so that they do not fail while your data is not there. After you have copied the data that your jobs need to the new filesystem, you can release the hold on your queued jobs.

    - `qrls $JOB_ID` will release a specific job ID, and `qrls all` will release all your jobs.

    Released array jobs will have the first task in status qw and the rest in hqw - this is normal.

    **FAQ: .bashrc and hidden files**

    _Where is my old .bashrc? Why are my jobs failing with module errors now? Why are my python packages not there?_

    Your `.bashrc` is in `/old_lustre/home/username/.bashrc`

    It begins with a dot and is a hidden file so will only show up with `ls -a` rather than `ls`. You can copy this across into your current home again. You may have put module load and unload commands in it, so are now getting module conflicts when your jobs run since otherwise the modules are still the default ones.

    This also applies to other hidden files or directories you may have, like `.condarc` and `.python3local` where you may have environments defined or packages installed.

    _After I move my files, will they still be read-only?_

    No, it is the old filesystem itself that was set to be read-only. After you copy your files to the new filesystem, 
    you will be able to edit them in the same way as before.

    **Project/shared spaces/hosted datasets**

    If you have an existing project or shared space or hosted dataset (in `/lustre/projects` aka `/shared/ucl/depts`) you will need to reapply for this space and we will need to recreate it on the new filesystem. We'll be sending another email separately to people we have listed as the owners of spaces.

    The same terms for quota increases and data deletion set out above will apply to project spaces so the data will 
    be deleted if they expire and are not renewed, after reminders. Where an access group (eg `ag-archpc-groupname`, 
    formerly `lgsh0xx`) has access to the space, we will contact all members of the group so they are still aware if 
    the original owner of the space has left.

    If you currently have an access group named like `lgsh0xx` for your space, as part of reapplying we will be 
    transferring this to a new access group named `ag-archpc-groupname`. These groups can be updated within half 
    an hour rather than only overnight.

    **Removal of old filesystem**

    `/old_lustre` will be available for three months, until 9am on Monday 7 July. It will then be
    unmounted and you will not be able to access it any longer.

    **Myriad at risk for first week**

    Myriad should be considered exposed to potential issues for the first week of running a full
    workload with the new filesystem, and so there might be interruptions to service if anything goes
    wrong or needs tuning differently.

    The new filesystem is GPFS (IBM Storage Scale) and not Lustre, for those who are interested.

    Additional FAQs will be added here based on questions we receive.

  - 2025-04-14 - **Myriad filesystem update and issues with symlinks**

    This is a quick rundown of what else happened on Myriad last week and then some tips for problems
    people have been having.

    After the new filesystem went live, we had a few issues on Wednesday and Thursday where some jobs
    were causing nodes to crash which was in turn causing the gpfs client to hang - which you will have
    seen as timeouts or very slow access on the login nodes. The hangs also meant that a few people had
    their new home directories only half-created, so didn't have a home directory that belonged to them
    when they logged in. We changed some configuration on the compute nodes to fix the issue (the jobs
    causing the problem were running out of virtual memory). People who had the home directory issue
    should have been sorted out on Thursday and Friday - let us know if anyone else still gets an error
    about their home directory not existing.

    We were running more smoothly by Friday. Issues like these are why we said the rest of that week was
    at risk, as there was likely to be something that needed adjusting once real jobs started.

    **Symbolic links and Scratch**

    You start out with an empty normal directory called Scratch in your home. What I had not considered
    is if you rsync the whole of your oldhome back in, then it will rsync the old Scratch symlink
    (shortcut) from oldhome and replace the empty Scratch directory with it. This only happens because
    that directory is empty.

    We have had tickets from some of you about finding that files are read-only that you think you have
    copied - it is because they are still really on the old filesystem.

    If you do an ls -al in your home you will be able to see if you have ended up with something similar
    to this:

    ```
    lrwxrwxrwx   1 cceahke staff          24 Sep 10  2024 Scratch -> /lustre/scratch/scratch/cceahke
    ```

    That shows you that Scratch is a symlink and is pointing to a location on the old filesystem.

    To fix, delete the symlink and recreate Scratch as a directory:
    
    ```    
    rm Scratch
    mkdir Scratch
    ```

    You can then go ahead and rsync the contents of oldscratch into Scratch so they are copied onto the 
    new filesystem correctly. You cannot accidentally delete the contents of oldscratch since it is 
    read-only.

    If you have not rsynced your home yet, you could add the `--safe-links` option to rsync, which tells 
    it to ignore any symbolic links that point outside the copied tree and any symlinks that are 
    absolute paths. So when copying home, the symlink to `/lustre/scratch/scratch` should then be 
    ignored: 

    ```
    rsync --safe-links -r -a ~/oldhome ~
    ```

    We are catching up on the quota and shared space requests we have received.

  - 2025-05-23 10:30 - Myriad filesystem issues last night and this morning

    We needed to stop jobs running last night at around 22:30 after something happened with Myriad's filesystem
    beginning around 17:00 and getting worse by 18:00 - if you've had error messages in your jobs about "stale
    file handles" or issues using the cluster interactively this is why.

    We're continuing to work out what happened and get everything running again. We will send more information
    when we have it.

  - 2025-05-23 18:20 - Re: Myriad filesystem issues last night and this morning

    We let jobs run this afternoon on part of Myriad and are continuing to allow them on the rest of the compute
    nodes in sections so that everything should be up and running over the bank holiday weekend.

  - 2025-06-25 11:40 - Myriad old filesystem removal at 9am on Mon 7 July

    This is a reminder that your `oldhome`, `oldscratch` and any shared spaces on `/lustre` are going to be
    unmounted on 9am on Monday 7 July.

    If you know that you cannot complete copying your data by then, please let us know asap. We can grant short
    term emergency quota increases on the new filesystem in advance of July review by the CRAG to allow you to
    copy your data off there before it is removed. (If you have already sent those in, we'll be looking at them
    shortly).

    Reminder: `gquota` shows your new filesystem quota. The `lquota` command will still show you the quota for
    your old space.

  - 2025-07-01 16:35 - Full outage for Myriad during maintenance window on 8 July; 2 week extension for old
    filesystem

    We will be using Myriad's next maintenance day on **Tues 8 July** to update some firmware and make some
    filesystem adjustments, and there will be a full outage all day where you will not be able to log in or
    access the filesystem. We are draining jobs for 8am that day to allow those tasks to be carried out.

    A job drain means that if your job won't have time to finish before the outage, it will not start and will
    remain in the queue until afterwards, when it will be scheduled as normal. You do not need to take any action.

    **2 week extension for old filesystem**

    We have also had several requests to extend the time period for access to oldhome and oldscratch on the old
    filesystem, which was due to be removed at 9am on 7 July. We are extending this for two weeks until
    **9am on Mon 21 July**. This is to give you time to finish copying your data onto the new filesystem.
    Your access will be interrupted during the maintenance period above.

  - 2025-07-08 12:00 - Today's outage postponed

    This outage has now been postponed and jobs have been re-enabled on Myriad.

    We will likely need to reschedule it before the next maintenance period, but will let you
    know once we have had some clarification from our vendors.

    Apologies for the interruption!

  - 2025-07-14 11:40 - Full outage for Myriad on 23 July

    We have rescheduled the Myriad outage for Weds 23 July.

    Our vendors will be replacing a part on Myriad's filesystem and we will also be doing some network reconfiguration.

    There will be a full outage all day where you will not be able to log in or access the filesystem. We are draining jobs for 8am that day to allow those tasks to be carried out.

    A job drain means that if your job won't have time to finish before the outage, it will not start and will remain in the queue until afterwards, when it will be scheduled as normal. You do not need to take any action.

    We expect the work to be completed on the 23rd. The system is also expected to be at risk the day after on Thurs 24 July - this means it will be back up, but there are more likely to be instabilities as a result of the previous work - things might go wrong and need additional rebooting.

    I will update this on https://www.rc.ucl.ac.uk/docs/Planned_Outages/ shortly.

  - 2025-07-23 19:15 - Outage extended

    We're now expecting Myriad to be fully available again by 14:00 tomorrow, Thursday July 24th, but if there are additional minor delays getting everything online that could still slip to the end of the day (18:00).

    This is due to delays starting the work caused by inconveniently scheduled safety drills.

  - 2025-07-24 15:46 - Myriad back in service

    Myriad is now available for use again, and jobs are running as normal.

    Please remember as you log in that the host keys have also been changed, as described in the email sent on Tuesday July 22nd with the subject "Host keys being updated on clusters on Weds 23 July". This also affects users of the Gold commands on Myriad, as these use SSH internally.

  - 2025-09-25 11:20 - Myriad planned outage for Tues 30 Sept - shutdown from 8am to 1pm

    On Tuesday 30 September, Myriad will be shut down from 8am to 1pm. You will not be able to log in and jobs will be held in the queue until after the outage is over. In the days before, jobs will only start if they can complete before the outage begins otherwise they will remain in the queue until afterwards.

    This is so we can change some filesystem configurations that will hopefully help with Myriad's filesystem performance.

    We are doing this between maintenance windows as we would like to make these improvements as soon as possible and also because there may be some further tweaks necessary on 14 October maintenance day, depending on the results.

  - 2025-10-02 12:25 - **Change to maximum memory requests in Myriad**

    We are changing the maximum amount of memory that jobs can be allocated on Myriad. 
 
    **Which jobs will this affect?**
 
    If you are submitting jobs that request all or nearly all the memory in a node, then your job will be rejected at submit time and you will need to adjust your memory request in the #$ -l mem= line of your jobscript. Or your job will only be able to run on the high memory nodes if it could previously run on the standard compute nodes.
 
    If you are submitting jobs that do not request all the memory in a node then nothing should change for you, but possibly fewer jobs will be scheduled on the same node at once which may increase queue times.
 
    **How much memory can I request?**
 
    On a standard Myriad compute node that has 192G physical memory we previously suggested asking for a maximum of 188G memory in total. This has reduced to 160G total. 
 
    (Please recall that memory requests are per core, so if you are asking for 36 cores then the maximum is 4.4G per core for your job to fit on a standard node).
 
    On a high memory node the most you can request is 1483G, reduced from 1536G.

    | Nodetype                                           |  Max memory                          |
    | -------------------------------------------------- | ------------------------------------ |
    | Standard Myriad node and GPU nodes (types D, E, L) |  max 160G, or 36 cores at 4.4G each. |
    | High memory nodes (types I, B)                     |  max 1483G, or 36 cores at 41.1G each. |
 
    The documentation at https://www.rc.ucl.ac.uk/docs/Clusters/Myriad/#node-types will be updated to show the maximum usable amount of memory.
 
    This change is to make sure there is enough memory left for the GPFS filesystem clients that run on the nodes and also GPFS caching - if there is not enough then this causes performance issues.
 
    Jobs that are already in the queue with larger memory requests will continue to run as normal until we make further changes on maintenance day of 14 October where we do intend to have another outage.

  - 2025-10-13 10:25 - Myriad outage tomorrow during maintenance day (14 Oct)

    This is a reminder that we are making some more changes on Myriad during maintenance day on Tuesday 14 October which need an outage, so jobs are being drained for tomorrow and will not begin unless they are short enough to complete before the outage. Otherwise they will remain in the queue until after when they will run normally (unless they are asking for more memory than is now available). 

    We currently expect the outage to last all day.

    We are changing the maximum memory requestable by a job, and the total amounts requestable have been updated in https://www.rc.ucl.ac.uk/docs/Clusters/Myriad/#node-types 

  - 2026-06-11 14:45 - **Myriad planned outages: 18 June, 11 July**

    **Outage on Thursday 18 June**

    Myriad will have a full outage on Thursday 18 June for at least half of the day. This is to apply a configuration
    change on Myriad's filesystem that is expected to improve performance. You may have noticed that git clones and
    similar operations can take a very long time at present and this will hopefully improve that somewhat.

    We do expect to have a further outage later on to properly address the root cause of these problems which has now
    been identified and will send updates when we know when that will be. This change should help in the meantime.

    Jobs will be drained for 8am on 18 June so if jobs cannot complete before then, they will remain in the queue and
    not start until afterwards. You do not need to take any action. You will not be able to log in during the outage.
    We will update you when access is restored.

    **Outage on Saturday 11 July**

    Work on the UCL Network Modernisation project will result in no access to Myriad between 09:00 - 13:00 on 11 July and
    it will be at risk until 17:00.

  - 2026-06-18 14:10 - Myriad planned outage over
  
    Jobs are running again on Myriad and you can log in again.

    Our configuration change was unsuccessful and not compatible with our current filesystem version, so we will be
    planning future updates to deal with the problem. (We had tried this one anyway on the recommendation of our vendor).

  - 2026-07-17 11:15 - **Myriad login issues this morning**

    We've been seeing two periods this morning now where you won't have been able to log in - the second one right now.
    (We have two util nodes that run the scheduler's qmaster and some monitoring functions and those were trying to fail
    over from one node to the other and not able to come back up on the second one).

    Logins are failing again now and I assume this is for the same reason but we are investigating.

  - 2026-07-17 12:30
    We think this is fixed now - we have sorted out why the nodes were not able to fail over to each other.
    Logins to Myriad are working again.

  - 2026-08-07 13:15 - **Myriad ACFS upgrade outage on 20 or 21 August**

    There will be an outage for Myriad on 20 or 21 August to upgrade the version of the filesystem software
    that the ACFS uses (ARC Cluster File System).

    - What is the ACFS?: https://www.rc.ucl.ac.uk/docs/Background/Data_Storage/#arc-cluster-file-system-acfs
    - How much space do I have on the ACFS?: https://www.rc.ucl.ac.uk/docs/Data_Management/#acfs-quotas

    Jobs will be drained for 8am on Thursday 20 August and there will be no access to the login nodes. If the
    work is not going ahead that day, we will allow access and jobs again until the morning of Friday 21 August
    where the same restrictions will apply.

    If your jobs cannot complete before the drain they will remain in the queue and will be scheduled again after
    the outage is complete. You do not need to take any action.

    Apologies for the uncertainty, we have external engineers coming to do this work on a number of different systems
    and the exact date they are working on the part that will affect Myriad is not fully determined so we need to
    drain for both days.

    This outage has been added at [Planned Outages](https://www.rc.ucl.ac.uk/docs/Planned_Outages/) and should show up shortly.

  - 2026-08-11 12:30 - **Myriad ACFS upgrade outage postponed**

    This scheduled outage of the Myriad cluster has been cancelled.

    There are some on-going issues with the back-up tape library system that we'd hoped would be fixed by this week,
    but aren't. Neither our folks nor IBM's want to risk upgrading the ACFS filesystem software without a back-up system
    holding current back-ups, so we're going to postpone this work.

    We'll let you know when we have new dates for this work.

  - 2026-09-18 12:10 - **Network Modernisation outage for Myriad on 24-25 Sept**

    The Network Modernisation outage to replace central UCL switches for Myriad is taking place on **Thursday 24 September**. 

    The outage may be completed within that day, but if it takes longer it will extend into Friday 25 September.

    There are quite a lot of switches in Myriad so we do expect this to take all day on Thursday at a minimum.

    We will be draining jobs on Myriad so that they will only start if they can complete before the outage, or else they
    will wait in the queue until it is over and they can be scheduled again. You do not need to take any action.

    There will be no access to Myriad when the switches are being swapped out.

    This message will be added to https://www.rc.ucl.ac.uk/docs/Status_page/#latest-on-myriad shortly. The planned outages
    are listed at https://www.rc.ucl.ac.uk/docs/Planned_Outages/

  - 2026-09-24 17:40

    The work on Myriad's network modernisation will be continuing into tomorrow, so access is not being restored yet.

  - 2026-09-25 16:15 - **Network Modernisation outage for Myriad complete**

    Myriad's login nodes and most of the compute is up and available again, and we will be starting jobs shortly once some
    test jobs are complete.

    A few nodes are down with network issues, including login16 and login18 which are part of Economics' paid nodes that run
    Rstudio, so for members of Economics, please be aware of that. They will stay down until they can be fixed in person.

  - 2026-10-12 17:20 - **Myriad and Kathleen GPFS upgrade outage for ACFS around 20 Oct**

    The Myriad and Kathleen outage that was previously scheduled for 18-19 Aug and 20-21 Aug has been rescheduled to
    happen sometime between 20-23 October.

    This outage is to upgrade the version of the filesystem software that the ACFS uses (ARC Cluster File System).

    - What is the ACFS?: https://www.rc.ucl.ac.uk/docs/Background/Data_Storage/#arc-cluster-file-system-acfs 
    - How much space do I have on the ACFS?: https://www.rc.ucl.ac.uk/docs/Data_Management/#acfs-quotas 

    We are draining jobs on both clusters for the morning of Tuesday 20 October. If the work is happening later in the
    week, we will allow jobs to start again and drain it for the correct day. 

    During the outage there will be no access to the login nodes and no jobs will be running. Jobs will remain in the
    queue and will start running again once we allow them to. You do not need to take any action.

    Apologies for the uncertainty, external engineers are carrying out the work and we do not know precisely which days
    they will be working yet. We will let you know as soon as we do.

    **Access to Myriad-ng**

    During this outage, we also intend to make some changes that will allow you to log in to "Myriad-ng", a part of Myriad
    that is upgraded to Red Hat Enterprise Linux 9 (RHEL9) as the operating system and Slurm as the scheduler. More
    information on this will be sent nearer the time.

    The outage is listed at https://www.rc.ucl.ac.uk/docs/Planned_Outages/ and this update will be added to https://www.rc.ucl.ac.uk/docs/Status_page/ shortly.

  - 2026-10-19 16:21 - **Outage moved to Weds 21 Oct**

    The Myriad and Kathleen outage for the ACFS software upgrade will not be happening on Tues 20 October. You will still
    be able to access the clusters on Tuesday and jobs will be running. (Sorry for the late notice, this is about external
    engineer availability).

    Jobs are being drained for the morning of **Weds 21 October** now.

    On Myriad we are definitely having an outage on Weds 21 October for the Myriad-ng access changes, even if there is no
    ACFS work taking place.

  - 2026-10-20 10:25 - **Issue with scheduler on Myriad**

    We're aware of a problem with the scheduler on Myriad this morning that results in errors like:

    `error: commlib error: got select error (Connection refused)`
    `error: unable to send message to qmaster using port 6444 on host "util01.myriad.ucl.ac.uk": got send error`

    when running qstat, qsub etc commands. The qmaster is part of the scheduler.

    This is not related to any of the planned outages and is being worked on.

  - 2026-10-20 10:35 - **Myriad and Kathleen GPFS upgrade outage for ACFS rescheduled to next week**

    The engineers are still not available and the outage for the ACFS software upgrade is being postponed until next week.

    We will be draining jobs on Myriad and Kathleen for Tuesday 27 October at 8am. Again, we are not sure precisely which
    day that week the ACFS work will happen, so the outages will move again if necessary. The day that they are happening,
    no jobs will be running and you will not be able to log in.

    Myriad is still having the outage tomorrow to give you access to Myriad-ng.

    Kathleen has no outage this week.

    Sorry again for the unpredictability.

  - 2026-10-20 12:10 - **Issue with scheduler on Myriad - fixed**

    This is fixed now and qstat and qsub should be working again as normal. Running jobs will not have been affected and
    jobs that were in the queue are still there. 

  - 2026-10-21 11:48 - **Myriad-ng information; scheduler outage last night**

    After the outage today finishes, part of Myriad's nodes will be in a portion that has been upgraded to RHEL9 as the
    operating system and Slurm as the scheduler. We refer to this part as Myriad-ng.

    Myriad-ng will contain a quarter of the cpu nodes (B and D type), one type L GPU node (4x 40G A100) and two type E GPU
    nodes (V100) - plus some owned nodes (Q,R,S). You can run `sinfo` to see the nodes that are in there.

    The documentation at the following links will update shortly:
    
    - https://www.rc.ucl.ac.uk/docs/Clusters/Myriad/ - contains info on the current split state and links to the following.
    - https://www.rc.ucl.ac.uk/docs/Supplementary/Slurm/ - has the Slurm commands
    - https://www.rc.ucl.ac.uk/docs/Supplementary/Slurm_Example_Jobscripts/ - has some example jobscripts

    You can't log in yet, we will send an update when the outage is over.

    **Logging in to myriad-ng**

    To access, after the outage log in to `myriad-ng.rc.ucl.ac.uk` instead of `myriad.rc.ucl.ac.uk`. This is a round-robin
    address for two login nodes, login21 and login22.

    You can do this via the ssh-gateway if you have set up keys on it (https://www.rc.ucl.ac.uk/docs/Remote_Access/):

    `ssh -J ssh-gateway.ucl.ac.uk myriad-ng.rc.ucl.ac.uk`

    Known issue: you cannot currently access myriad-ng.rc.ucl.ac.uk directly if you are on the VPN or on Eduroam on campus.
    We are trying to get this sorted out as it is unclear what the issue with routing is. You can still go through the
    ssh-gateway in these cases.

    You can also log into myriad's old login nodes as usual and then `ssh login21` or `ssh login22` to get to the myriad-ng
    login nodes. It will ask for your password. 

    **Software stack**

    The new software stack is primarily managed by Spack. There is a new top-level module called `ucl-stack/2026-07` that makes
    this version of the stack available to you. The intent is that we'll have more regular updates of the whole stack over time,
    and the current and previous one will be available and older ones are deprecated then deleted.

    There is a new `default-modules/2026-07` that loads some modules by default for you.

    The default compiler is now GCC and the default MPI is OpenMPI.

    Type `module avail` to see the software. We have kept a lot of dependencies for software as hidden modules that don't show up
    in the list by default, but you can see them with `module avail --all` or by searching for something specific, like
    `module avail libpng`. You will see that there is a hash value at the end of the module name for these hidden modules.

    To make the modules available on both the old and new halves of Myriad, we have made changes to your `.bashrc`, a file in
    your home directory that sets some things up every time you log in. If you had a custom .bashrc, this will still be used on
    the old half of Myriad. 

    If you had installed software in your home directory, this is unlikely to work on myriad-ng as all the system libraries have
    changed. It will probably need a new install for myriad-ng. (You have the same home directory with the same contents on both
    halves of Myriad).

    **Running jobs**

    The scheduler is now Slurm. Your jobscripts will need to be rewritten as Slurm jobscripts, and there are different commands
    for submitting jobs and checking your job status. Please see the following documentation pages for specifics on using Slurm,
    and note there are specific sub-sections within each page for the Myriad configuration.

    - https://www.rc.ucl.ac.uk/docs/Supplementary/Slurm/
    - https://www.rc.ucl.ac.uk/docs/Supplementary/Slurm_Example_Jobscripts/
    
    **Filesystem issues**

    Myriad's ongoing filesystem issues present more strongly on myriad-ng. We understand this is frustrating, but in order to fix
    the problem, we need all of Myriad on RHEL9 first. So please do try submitting jobs on myriad-ng. Your files are accessible
    from the old half of Myriad and the new, and it may be easier to read and edit files from the old half.

    **Timelines for full migration**

    If we do not receive reports of major issues with the software stack, we are looking to put all of Myriad into Myriad-ng during
    the week of 16 or 23 November. Please do report any issues to rc-support@ucl.ac.uk. There will be a delay in Open OnDemand
    availability on the new system while we do the setup work. 

    Once all of Myriad is on RHEL9 then we will schedule outages for the remedial filesystem work.

    **Scheduler issue on Myriad last night**

    We had a reoccurrence of the scheduler problem on current Myriad at 21:33 last night, before the outage began. We will do further
    investigation of what caused it.

  - 2026-10-21 17:55 - **Myriad update**

    The move of nodes into Myriad-ng has been successful.

    It has taken some time to sort out the scheduler on current Myriad and we still aren't sure why it has started
    having issues the last two nights. 

    We are allowing logins to Myriad and Myriad-ng.

    Jobs will be enabled on Myriad-ng in Slurm in about an hour when some performance tests complete.

    On Myriad, we will enable jobs tomorrow to make sure we are present if something starts going wrong again with SGE (the
    current scheduler).

    **Q&A:**

    Q: Have the paid nodes/Gold priority access been migrated?

    A: Not yet. If you want your paid node/Gold migrating sooner, email rc-support@ucl.ac.uk and let us know, otherwise
    you will be in the last tranche migrated. People with Gold will temporarily be given their time as dedicated nodes instead,
    as the replacement for Gold requires some more infrastructure to be set up first (with a portal).

    Q: When are all the GPU nodes being migrated?

    A: We will be migrating them in portions over the next few weeks, along with more CPU nodes. Prior to the final migration,
    there will be just a few GPU nodes left in current Myriad. We will let you know what we are migrating when.

  - 2026-10-22 13:10 - **Myriad update**

    Sorry, we got ahead of ourselves and had left out two very important changes to allow you to use myriad-ng successfully.

    As of 11am today you should all have been able to log in to myriad-ng, and as of 12:00 you should all have been able
    to submit Slurm jobs. 

    We are still cleaning up Myriad's scheduler on the SGE side, so jobs there are not enabled yet. Work is ongoing.

  - 2026-10-22 16:40 - **Jobs re-enabled on SGE Myriad**

    Jobs have been re-enabled on the SGE part of Myriad.

  - 2026-10-23 10:20 - **Myriad and Myriad-ng updates**

    Unfortunately, there was an issue with the client-cluster management node for the Myriad-ng filesystem, which led to
    instability across the cluster. The decision was made around 6pm last night to block logins until it can be resolved.
    You’ll see an `Unscheduled Maintenance` message if you try and connect. We’ll send an update when logins are re-enabled.

    On Myriad as part of the SGE scheduler fix we rebooted the nodes to apply a patch and the GPU nodes came back up in an
    incorrect state. It has been resolved but there may have been a period last night where GPU jobs tried to run and would
    have failed.

  - 2026-10-26 10:00 - **Myriad and Kathleen problems; ACFS outage update**

    On Friday evening, Kathleen's mount of the ACFS started hanging. This caused the login nodes to hang, so new logins would
    have failed. At that point, the mount from the compute nodes was still ok, and jobs kept running. Later on, it also failed
    from the compute nodes.

    On Saturday in the very early morning, the mounts of the ACFS and RDSS (including biomed) on Myriad also hung, affecting the
    login nodes and all the compute. Compute nodes were failing job startup checks as a result, so jobs were cycling between `Rr`
    and `Rq` and not able to start properly.

    The RDSS and ACFS issues are ongoing.

    They are currently unmounted from all the login nodes, so you can log in, but not see the ACFS or RDSS.

    The compute nodes still have hanging mounts so cannot start jobs. We have put user holds on all jobs on Myriad and Kathleen.
    On Myriad they will show as having a `h` in the status, on Kathleen they show as `JobHeldUser`.

    We still have the scheduled ACFS outage from tomorrow. 

    **We plan to avoid a full outage for the ACFS work**

    What we intend to do is to unmount the ACFS from all compute nodes. This will mean that jobs that don't use the ACFS will be
    able to run, but jobs that use the ACFS will not. Once this is done, we will tell you, and at that point you will be able to
    remove the holds from your jobs that don't use the ACFS, and those jobs will run. We will keep it this way throughout the
    ACFS work - so there will not be another full outage due to the ACFS this week, and jobs using only Myriad's or Kathleen's
    parallel filesystem will be able to run fine.

    We will give you instructions on how to remove the holds once the compute nodes are ready to successfully run jobs. 

    Right now, please leave your jobs in the queue and do not do anything.

    **Myriad-ng**

    Access to Myriad-ng was still being prevented as was emailed on Friday morning. On attempting to log in, it will say
    `Unscheduled maintenance` and close the connection. On Myriad-ng we still need to fix its management node for connections
    to Myriad's filesystem.

  - 2026-10-26 11:30 - **Myriad and Kathleen jobs can be released**

    Myriad and Kathleen are ready for you to release job holds, if your job doesn't use the ACFS.

    Please leave jobs that need to use the ACFS in the queue as it is not accessible and if you release them they will fail.
    (If they are using files in the ACFS directory in your home, they are using the ACFS).

    **On Myriad:**

    - `qrls $JOB_ID` (eg `qrls 12345`) will release the job with that ID.
    - `qrls` followed by a space-separated list of job IDs will release that list of jobs, eg `qrls 12345 12346 12347`
    - `qrls all` will release the holds on all your jobs.

    **On Kathleen:**

    - `scontrol release` followed by a job ID or comma-separated list of job IDs will release those jobs, eg `scontrol release 12345,12346,12347`

    **Myriad-ng**

    Myriad-ng is still not accessible. 

  - 2026-10-27 16:40 - **Scheduler issue on Myriad; ACFS upgrade ongoing**

    Myriad's scheduler is having the same issue as before, and the qmaster is down and commands like qstat and qsub
    are giving this error:

    `error: commlib error: got select error (Connection refused)`
    `error: unable to send message to qmaster using port 6444 on host "util01.myriad.ucl.ac.uk": got send error`

    We were checking if we could fix it quickly, but this is not possible and we will not be running jobs until tomorrow at least. 

    The scheduler's database seems to be being corrupted occasionally when some jobs end. We aren't sure why this has suddenly
    started happening and it seems unrelated to the contents of the jobs. It can take a while to clean up. It is separate from
    the ACFS work.

    **ACFS upgrade**

    This work is ongoing. I was asked to make it clear that the RDSS is also not mounted from the login nodes of Myriad or
    Kathleen at present, to prevent any issues with login nodes hanging if either the ACFS or RDSS become unresponsive during
    the upgrades.

  - 2026-10-28 11:10 - **Myriad updates**

    One of my colleagues did heroically get Myriad's scheduler sorted out again last night, so jobs with the holds released
    have continued to run overnight and you can release more held jobs or submit more new jobs today.

    We'll be reviewing when we can remount the ACFS and RDSS and will update you when those are available again.

    Myriad-ng has been sorted out and you can log into it again. We expect jobs to be re-enabled on Myriad-ng later today.
    Running `sinfo` will show you if the nodes are still in maintenance mode.

  - 2026-10-29 11:20 - **ACFS and RDSS are mounted from the login nodes on Myriad and Kathleen**

    Upgrades are continuing but we think it is safe to mount the RDSS and ACFS from the Myriad and Kathleen login nodes again.
    They are still not mounted from the compute nodes.

    This means if you have an RDSS space (Research Data Storage Service), it is accessible from `/rdss` or `/biomed`.

    The ACFS directory in your home will work again, and also the full address at `/acfs/users/username`.

    Jobs still cannot access the ACFS.

    If there are any issues with the mount points for these, they will cause hangs on the login nodes only and will not affect
    the currently running jobs. If this happens, we can unmount them again from the login nodes.

  - 2026-11-03 14:25 - **Loss of external connectivity on 14 Nov, jobs will be held on 13 Nov**

    UCL network modernisation work will cause a loss of external connectivity from all clusters on Saturday 14 November.

    This means that jobs that run completely internal to the cluster should be able to continue, but anything that needs to
    connect to something else will not be able to for at least part of the day and there will be no login access when
    connectivity is down.

    To prepare for this, we will unmount the ACFS and RDSS from Myriad and Kathleen on Friday 13 November and put holds on
    all jobs again. 

    If your job does not use the ACFS or any other external resource, including license managers or needing to download software,
    you can release the holds on Friday, any parts of Saturday where you have access or on Sunday.

    We will make the RDSS and ACFS available again from Myriad and Kathleen on Monday 16 November and release the remaining holds.

    **On Myriad SGE:**

    - `qrls $JOB_ID` (eg `qrls 12345`) will release the job with that ID.
    - `qrls` followed by a space-separated list of job IDs will release that list of jobs, eg `qrls 12345 12346 12347`
    - `qrls all` will release the holds on all your jobs.

    **On Kathleen and Myriad-ng:**

    - `scontrol release` followed by a job ID or comma-separated list of job IDs will release those jobs, eg `scontrol release 12345,12346,12347`

  - 2026-11-04 13:35 - **Loss of external connectivity on 14 Nov postponed**

    The proposed UCL network modernisation outage of 14 November has now been postponed until next month, date to be confirmed.

    Nothing will be happening on 13-14 Nov now.

  - 2026-11-04 14:25 - **Security updates being run on Kathleen, Myriad-ng, Young-ng today**

    We have some security updates and a minor Slurm update to roll out on the RHEL9 clusters (Kathleen, Myriad-ng,
    Young-ng). The security updates need applying as soon as possible, so we will be doing this today.

    The login nodes will be rebooted one at a time and there will be console messages explaining what is happening
    if you are logged in to that one, with plenty of notice.

    The compute nodes will have a rolling reboot, so after jobs finish on each one they will reboot and pick up the
    updated system image.

    There will not need to be an overall outage of the clusters.

    If anything does temporarily time out, it should be available again shortly.

  - 2026-11-09 10:30 - **Myriad SGE scheduler down at weekend, now fixed; More nodes being migrated to Myriad-ng**

    Myriad's SGE qmaster went down again on Sunday and you would have seen these errors:

    `error: commlib error: got select error (Connection refused)`
    `error: unable to send message to qmaster using port 6444 on host "util01.myriad.ucl.ac.uk": got send error`

    This was fixed this morning and you should be able to run qstat and qsub again.

    **More nodes being migrated into Myriad-ng**

    On Wednesday this week we are going to move these nodes into Myriad-ng:

    - One general access T node, two paid T nodes
    - Another quarter of the standard compute nodes
    - 8x type-E GPU nodes
    - 3x type-L GPU nodes
    - 1x type-U GPU node

    There will need to be a brief scheduler outage on Myriad-ng for us to update the configuration. We will let you know
    when that is happening.

  - 2026-11-10 11:10 - **Myriad SGE scheduler issues again**

    On the SGE part of Myriad, the qmaster is having issues again. We are working on it.

    Commands like qsub and qstat will be giving this error:

    `error: commlib error: got select error (Connection refused)`
    
    `error: unable to send message to qmaster using port 6444 on host "util01.myriad.ucl.ac.uk": got send error`

    Sorry about this, it happens when it corrupts some of the information in its job database when some jobs terminate and
    we work around it by identifying and removing the completed jobs it has issues with which requires some manual work, but
    we still don't know why it started doing this all of a sudden. It has no relation to the job contents.

  - 2026-11-10 13:05 - **Myriad SGE scheduler issues fixed**

    The problem with the scheduler was fixed on the SGE part of Myriad at around 12:25 and you should be able
    to run qsub and qstat again.

  - 2026-11-11 10:05 - **Myriad SGE scheduler issues again**

    This just happened again at 10am today, we are working on it.

  - 2026-11-11 11:05 - **Myriad SGE scheduler issues fixed**

    Myriad's SGE scheduler is fixed again.

#### Latest on Myriad

  - 2026-11-17 13:40 - **Migration of next quarter of nodes to Myriad-ng on 24 Nov**

    We will be migrating the next quarter of nodes from SGE Myriad into Myriad-ng on Tuesday 24 November. 

    The nodes will be drained on the SGE side for that morning, so won't start new jobs that cannot finish in time.

    As before, there will be a brief scheduler outage on Myriad-ng for us to update the configuration so there may be
    a short period where you cannot run squeue and sbatch.

    We will be moving:

    - 78 type-D standard compute nodes
    - 4 type-B high memory nodes
    - 4 type-E V100 GPU nodes
    - 1 type-L A100 GPU node
    - 1 type-V A100 GPU node
    - 2 type-T CPU nodes.

    These are all general use nodes.

    We are collecting requests for more software to be installed on Myriad-ng, so do let us know if there is something
    you are waiting for and haven't already asked us for. (MATLAB is in progress).

  - 2026-11-25 11:25 - **Three quarters of compute in Myriad-ng**

    We've had a couple of questions about queue lengths on original Myriad, so here is a reminder than three quarters of
    Myriad's compute is now in Myriad-ng as of yesterday. If you are still only using the original SGE part of Myriad, your
    jobs will be queueing a lot longer as there are fewer nodes to run them on.

    We would ideally like to migrate all of Myriad into Myriad-ng before the Christmas break, if this is doable. So please do
    look at moving your work to Myriad-ng if you have not had a look yet.

    We are building up a list of additional requested software on Myriad-ng and will be prioritising the installs based on demand. 
    As before, you can also install software in your own space on Myriad, and if it requires certain libraries, have a look at 
    `module avail --all` for that library so you can load existing modules. Any Python packages will have `py-` at the start of the 
    name, so `py-numpy` and `py-matplotlib` rather than `numpy` and `matplotlib`. The Python packages are mostly dependencies of other 
    end applications, so are hidden modules by default, but you can see them all with `module avail --all py`. 

    Information on Myriad-ng is at [Myriad - New operating system and scheduler](https://www.rc.ucl.ac.uk/docs/Clusters/Myriad/#new-operating-system-and-scheduler) - you log in to `myriad-ng.rc.ucl.ac.uk`.

    The emails we have previously sent about the migrations are included at [Status page - Latest on Myriad](https://www.rc.ucl.ac.uk/docs/Status_page/#latest-on-myriad)

    **UCL Network Modernisation outage**

    While I am emailing you, the UCL Network Modernisation outage has been rescheduled to Saturday 12 December and is now listed 
    at [Planned Outages](https://www.rc.ucl.ac.uk/docs/Planned_Outages/) - we will send a reminder and details like before closer to 
    the time. The ACFS and RDSS will be unavailable on Myriad from the Friday and during that weekend.


### Kathleen

  - 2024-09-05 - Kathleen outage for new filesystems on Tues 10 September - action required 

    The previously-announced Kathleen outage for new filesystems will now take place on maintenance 
    day next week, **Tuesday 10 September**. 

    The Kathleen cluster will go into maintenance on Tuesday 10 Sept 2024 from 9:00. Logins to 
    Kathleen will not be possible until the maintenance is finished. Any jobs that won’t finish by 
    the start of the maintenance window will stay queued. We aim to finish the maintenance within 
    one day, so that you can access Kathleen again on Weds 11 Sept.
 
    **We are implementing a number of changes to how data is stored on Kathleen:**

    * The current Lustre filesystem will be replaced with a new Lustre filesystem. The old Lustre is 
      running on aging and error-prone hardware, and suffers from performance issues, especially for 
      interactive work on the login nodes. The new Lustre should provide a vastly better experience.
    * The Kathleen nodes will mount the ACFS (ARC Cluster File System) which is ARC’s new centralised 
      storage system that will (eventually) be available on other ARC systems (e.g. Myriad) too. 
      ACFS will be available read-write on the login nodes but read-only on the compute nodes.
    * Going forward, only the data on ACFS will be backed up. **Please note that the data on the new 
      Lustre will not be backed up, not even data under `/home`**.
 
    **After the maintenance, you have the following storage locations:**

    * `/home/username`: your new home directory on the new Lustre; not backed up (this is a change 
      to the current situation)
    * `/scratch/username`: your new scratch directory on the new Lustre; not backed up
    * `/acfs/users/username`: your ACFS directory; backed up daily; read-only on the compute nodes
    * `/old_lustre/home/username`: your old home directory on the old Lustre; read-only
    * `/old_lustre/scratch/username`: your old scratch directory on the old Lustre; read-only

    You will also have a `~/ACFS` shortcut/symbolic link in your home that points to `/acfs/users/username`.
 
    If you are looking in your `/old_lustre/home/username/Scratch` symbolic link, that will direct you 
    back to your **new** Scratch not your old Scratch because it uses an absolute path. Please make sure 
    to access old Scratch using `/old_lustre/scratch/username`.

    **What you will need to do (after the maintenance):**

    * After login, you will notice that your new home and scratch directories are mostly empty. 
      Please copy any data you need from your old home and scratch directories under `/old_lustre` to 
      the appropriate new locations.
        - E.g. `cp -rp /old_lustre/home/username/data /home/username` will recursively copy your old 
          `data` directory and everything in it into your new home, while preserving the permissions.
    * Any data that you consider important enough to be backed up should be copied into your ACFS 
      directory instead.
    * You have **three months** to copy your data. After this, the `/old_lustre` will become unavailable.
    * Your queued jobs will be held (showing status `hqw` in `qstat`) and won’t start running 
      automatically, as their job scripts will likely refer to locations on `/lustre` which won’t exist 
      until you have copied over the data. After you have copied the data that your jobs need to the new 
      Lustre, you can release the hold on your queued jobs.
        - E.g. `qrls $JOB_ID` will release a specific job ID, and `qrls all` will release all your jobs.
        - Released array jobs will have the first task in status `qw` and the rest in `hqw` - this is normal.
    * Depending on the amount of data, the copying may take some time, especially if you have many small 
      files. If you are copying data to ACFS and you don’t need immediate access to each file individually, 
      consider creating tar archives instead of copying data recursively.
        - E.g. `tar -czvf /acfs/users/username/myarchive.tar.gz /old_lustre/home/username/data` will 
          (c)reate a g(z)ipped archive (v)erbosely in the specified (f)ilename location. The contents will be 
          everything in this user's old `data` directory. 

    Further reminders will be sent before `/old_lustre` is removed on 11 December.

    **Kathleen quotas**

    You will continue to have one quota on Kathleen, with a default value of 250G that includes your 
    home and Scratch. If you have an active quota increase request that has not reached its requested 
    expiry date on your old space, we will be recreating these on the new space. As stated above, 
    `/home` will no longer be backed up.

    **ACFS quotas**

    You will have 1T of quota on the ACFS. You will be able to check this with the `aquota` command.

    The ACFS has dual locations for resilience, and as a result standard commands like `du` or `ls -al` 
    will report filesizes on it as being twice what they really are. The `aquota` command will show you 
    real usage and quota. One of the reasons for the previous delay is that we tried to get filesizes to 
    report correctly in all circumstances, but that was not possible so we decided it was less confusing 
    if everything other than `aquota` always showed double. 

    For those interested, the ACFS is a GPFS filesystem.

    This outage will show shortly on [Planned Outages](https://www.rc.ucl.ac.uk/docs/Planned_Outages/) 
    and the ACFS information will be added to our documentation.

    We apologise for the inconvenience, but we believe these changes will help to provide a more performant 
    and robust service in the future.
 
    Please email rc-support@ucl.ac.uk with any queries or raise a request about Kathleen via 
    [UCL MyServices](https://myservices.ucl.ac.uk/).

  - 2024-09-11 09:35 Kathleen filesystem outage complete

    The outage is complete and you can log in and access your new home, Scratch and ACFS directories 
    on Kathleen.

    In addition to the information given previously:

    - You will have a `~/ACFS` shortcut/symbolic link in your home that points to `/acfs/users/username`
    - If you want to copy data and preserve the permissions, use `cp -rp` rather than `cp -r`
    - If you are looking in your `/old_lustre/home/username/Scratch` symbolic link, that will direct you 
      back to your new Scratch not your old Scratch because it uses an absolute path. Please make sure to 
      access old Scratch using `/old_lustre/scratch/username`

    This will be added to https://www.rc.ucl.ac.uk/docs/Status_page/#kathleen and has been updated in the 
    original message there.

    The message you see when first logging in to Kathleen has been updated with the change to backed-up 
    locations and ACFS information.

    We have these additional pages in our documentation:

    - https://www.rc.ucl.ac.uk/docs/Background/Parallel_Filesystems/ (parallel filesystem concepts)
    - https://www.rc.ucl.ac.uk/docs/Background/Data_Storage/ (data storage locations we provide)
    - https://www.rc.ucl.ac.uk/docs/Data_Management/ (how to check quotas, transfer ownership of files)

    **Terms & Conditions update**

    We have updated our Terms and Conditions (https://www.rc.ucl.ac.uk/docs/Terms_and_Conditions/) - 
    please take a look. It now defines our data retention policies and when we can access your data, 
    among other things. 

  - 2024-11-28 14:00 - **Reminder: Kathleen /old_lustre removal on 11 Dec; later upcoming changes**

    This is a reminder that access to `/old_lustre` will be removed on **Monday 11 December**, so if 
    you still have files in your old home and scratch directories, they will no longer be accessible 
    after this time.

    Here's the previous information sent out on how to check that and how to copy your data: 
    https://www.rc.ucl.ac.uk/docs/Status_page/#kathleen

    Note: do check for hidden files starting with a `.` as well, such as customisations you may have 
    added to your `.bashrc`, config files for programs like `.vimrc` and other directories like `.conda`, 
    `.python3local`, `.julia`, `.cpanm` where you may have installed packages or have other 
    environments or configuration.

    These are visible to `ls -a` but not to `ls`.

    **Later upcoming changes**

    You may be aware that we are working to update the operating system on all our clusters to RHEL 9. 
    Kathleen is likely to be the first deployed. There will be more details nearer the time, but this will 
    involve an outage and after it the operating system will be updated, the software will be rebuilt and we 
    will have Slurm as our scheduler instead of SGE.

    We've had questions from some of you about VSCode, since it will stop connecting to unsupported 
    operating systems in February 2025 - once we have updated the operating system it will be able to connect 
    again. 

    Right now we don't have a timescale for this but will be letting you know when we do. Development work 
    is ongoing. Documentation will be updated for what you will need to do with jobscripts and job submission 
    commands. This is just to let you know that these changes are coming.

  - 2024-12-11 09:10 - Kathleen /old_lustre removal

    11 Dec is not a Monday, contrary to my previous email. As a result, we will leave `/old_lustre` 
    mounted on Kathleen until **Monday 16 December**. If you still have files in your old home and 
    scratch directories, they will no longer be accessible after this time. It will be unmounted at
    or shortly after 9am.

  - 2025-02-10 - **OS, software stack and scheduler update news**

    This is to keep you informed about upcoming changes to Kathleen.

    **Live now:**

    * Research Data Storage Service mount point on login nodes

    If you have an RDSS project, you can now access that read-write on the Kathleen login nodes at `/rdss`.
    There are subdirectories `rd00`, `rd01` that contain projects with names beginning
    `ritd-ag-project-rd00` or `ritd-ag-project-rd01` and so on. You cannot access it from the compute
    nodes. You should `cp` or `rsync` data to your home, Scratch or the ACFS via the login nodes before
    doing any computation using the data.

    **Incoming:**

    * OS upgrade to RHEL 9.5
    * Scheduler move to Slurm
    * New software via Spack

    We will be moving to RHEL 9.5 as our operating system and Slurm as our new scheduler.

    We will send more updates when we are ready to roll it out - more info should be coming in the next 
    couple of weeks. It will be available on Kathleen first.

    Our user documentation will be updated with examples of Slurm jobscripts instead of the SGE ones we
    currently have. Slurm uses `srun` and `sbatch` commands instead of `qsub`, if you have come across
    those in other software documentation.

    The OS upgrade should allow you to run more recent binaries that currently give errors about GLIBC
    being too old. System tools will be newer and may look a little different.

    We are also creating a new small software stack built with Spack. This will available to you to test
    before the OS upgrade, then rebuilt again after it, so it will change slightly in the meantime. Do
    let us know if applications you use in it are missing options we currently have or not working as
    you expect.

    We are aware there is a new CASTEP to add, and we can't install the recommended newer Intel OneAPI 
    compilers to build the newest VASP until after the OS upgrade.

    Most of the existing software stack will be reinstalled for the new OS. We are looking to remove
    some of the oldest installs and modules that are not being used in jobs. We then intend to prune
    this further over time and add newer versions into the Spack stack.

    **Documentation links**

    The SSL certificate for www.rc.ucl.ac.uk is due to expire at midnight on 12 Feb. We're getting a
    new one but there might be a gap if it can't be renewed in time. If that happens your browser may
    prevent you accessing that link because the certificate is expired.

    * [mkdocs-rc-docs on Github](https://github-pages.arc.ucl.ac.uk/mkdocs-rc-docs/) will work

    If there is a gap when the certificate expires we'll update the links in the message you see when
    you log in to the cluster, but if you are using an existing link or bookmark for www.rc.ucl.ac.uk
    at that point you will get an error or warning about the expired certificate.

    (This did not happen, the certificate was renewed in time).

  - 2025-02-17 - **New test software stack available**

    There is a test version of our next software stack available now on Kathleen. This has a small 
    number of packages at present. What is in it and the names of modules are liable to change over 
    time, so please do not rely on it for production work. Instead, please test whether the 
    applications you intend to use work the way you would expect.

    This stack is built using [Spack](https://spack.readthedocs.io/en/latest/).

    To use:

    ```
    module load beta-modules
    module load test-stack/2025-02
    ```

    After that, when you type `module avail` there will be several sections of additional modules at 
    the top of the output.

    Not everything contained in the stack is visible by default - we have made the applications that 
    we expect people to use directly visible and lots of their dependencies are hidden. These will 
    show up if you search for that package specifically, for example:

    ```
    module avail libpng
    -------------------------- /shared/ucl/apps/spack/0.23/deploy/2025-02/modules/applications/linux-rhel7-cascadelake --------------------------
    libpng/1.6.39/gcc-12.3.0-iopfrab
    ```

    This module does not show up in the full list but is still installed. It has a hash at the end 
    of its name `-iopfrab` and this will change over time with different builds.

    If you find you are needing one of these modules often, let us know and we'll make it one that 
    is not hidden in the next release of this stack.

    The stack will be rebuilt for the operating system upgrade and moved out from beta-modules.

    This information is available at 
    [Kathleen test software stack](https://www.rc.ucl.ac.uk/docs/Clusters/Kathleen/#test-software-stack)

  - 2025-06-06 12:10 - Kathleen operating system and scheduler upgrade

    We are intending to upgrade half of Kathleen to the new operating system (RHEL9) and scheduler
    (Slurm) and give you access on **Weds 18 June** if all goes well.

    We are draining half of the compute nodes in preparation for this.

    We intend to run old Kathleen and new Kathleen in parallel for a while to allow any problems to
    be found, more software to be installed, and for you to gradually move over to the new environment
    while still being able to use the old one so your work is not interrupted.

    Maximum jobsize on old Kathleen will be 70 nodes during this time.

    We will give you instructions on how to access new Kathleen login nodes and what the Slurm
    jobscripts should look like nearer the time.

    We will not have Apptainer available straight away - we intend to add it later.

  - 2025-06-18 17:05 - Kathleen operating system and scheduler upgrade

    The upgraded half of Kathleen is now available.

    To access, log in to `kathleen-ng.rc.ucl.ac.uk` instead of `kathleen.rc.ucl.ac.uk`. This is a
    round-robin address for two login nodes. If you are outside UCL, use the ssh-gateway or VPN as
    usual.

    If you need to access the new login nodes individually, for now you can use these addresses:
    ```
    login21.kathleen.rc.ucl.ac.uk
    login22.kathleen.rc.ucl.ac.uk
    ```

    We have updated documentation at:

    - https://www.rc.ucl.ac.uk/docs/Clusters/Kathleen/ - contains info on the current split state and links to the following.
    - https://www.rc.ucl.ac.uk/docs/Supplementary/Slurm/ - has the Slurm commands
    - https://www.rc.ucl.ac.uk/docs/Supplementary/Slurm_Example_Jobscripts/ - has a couple of example jobscripts

    The new software stack is provided by the `ucl-stack/2025-05` module, and we have a new
    `default-modules/2025-05` that should also be loaded by default. We have made a change to the
    top of everyone's `.bashrc` to make sure that the different default-modules are set
    appropriately on both old and new Kathleen.

    We do not currently have screen installed - we do have tmux.

    Over the next few weeks we expect to be installing more software, fixing any issues and updating the
    documentation further.

    We expect to be running both halves of Kathleen for a month. If more work is required we may run old
    Kathleen for a bit longer.

    For any of you using VSCode, it should be able to connect to new Kathleen. The operating system on old
    Kathleen (and Myriad) is old enough that current versions will no longer connect there.

  - 2026-03-02 10:00 - Overheating happening in Kathleen - nodes being switched off

    There is overheating in the datacentre where Kathleen is and we are switching off compute nodes. It is possible
    that Kathleen will be fully down depending on what else is affected - at present the login nodes and filesystem
    are still up. We will investigate the cause and bring it back up when it is safe to do so.

  - 2026-03-03 16:25 - **Overheating in Kathleen update**

    We have found the root cause of the datacentre overheating issues, and works will be taking place tomorrow to fit
    replacement water-cooled doors to some cabinets in there. There were issues with leaks in the pipes and hoses to
    the doors, and this caused coolant shutdowns and subsequent overheating in adjacent cabinets.

    Assuming the door replacement goes ahead as scheduled and everything is at normal temperature afterwards, we should
    be able to bring Kathleen back into service after the works tomorrow, minus one cabinet of compute nodes.
 
    **Further work in a few weeks**

    We expect to need a one-day outage and full shutdown in a few weeks to fix a slow underfloor leak that currently has
    a temporary fix. It requires draining the coolant so needs a full outage. We will let you know when that is scheduled.

    **Easter electrical work**

    We expect there to also be an outage during Easter for annual electrical testing in the datacentre but do not have
    dates for this yet. 

    The planned outages are listed at [Planned Outages](https://www.rc.ucl.ac.uk/docs/Planned_Outages/) and will be updated
    as well when we have dates.

    My apologies for the interruption to your work, and hopefully we now have the situation understood and under control.

  - 2026-03-05 09:40 - **Kathleen running again**

    The door replacements went ahead successfully and jobs were running again by around 18:00 last night. 

    The further planned outages are listed at [Planned Outages](https://www.rc.ucl.ac.uk/docs/Planned_Outages/) and will
    be updated as well when we have dates.

    We intend for all of Kathleen's nodes to be in the new RHEL9+Slurm portion by the end of March, so if you haven't tried
    that section out yet, please do: [Kathleen New OS and Scheduler](https://www.rc.ucl.ac.uk/docs/Clusters/Kathleen/#new-operating-system-and-scheduler). (We are currently working on getting the next set of software installed, which I know some of you are waiting for).

  - 2026-04-13 16:00 - **New software stack available on Kathleen - will be made default in 2 weeks**

    On the new half of Kathleen there is now a `ucl-stack/2026-03` module as well as the previous `ucl-stack/2025-05`. 

    Additional software it provides includes:
    
    - openfoamplus 2112 and 2312 (module name `openfoam`)
    - paraview
    - R 4.5.2 and the corresponding bundle package `r-4.5.2_bc-3.22` with many R and Bioconductor packages included
    - VMD
    - Grace
    - GULP
    - glpk
    - CP2K 2025.2
    - CRYSTAL23
    - parallel
    - openbabel
    - ORCA 6.1.1

    The `2025-05` stack is being left as the default for the next two weeks, after which the 2026-03 stack will be made the default (so if you module load ucl-stack without a version included what you get will change, but if you load a specific version you will continue to get that version).

    To use now, do this on the login nodes or in your jobscripts:

    `module purge`
    
    `module load ucl-stack/2026-03`
    

    You can then run module avail to see the new modules.

    You should see output that looks like this:

```
    ----------------------------------- /apps/spack/0.23/deploy/2026-03/modules/linux-rhel9-cascadelake ------------------------------------
    apr-util/1.6.3/gcc-12.3.0                                         libxcursor/1.2.2/gcc-12.3.0                           
    apr/1.7.5/gcc-12.3.0                                              mpi/intel-oneapi-mpi/2021.14.0/intel-oneapi-2024.2.1  
    (lots more modules)

    ------------------------------------------------- /apps/hpc-modulefiles/kathleen/core --------------------------------------------------
    default-modules/2025-05  default-modules/2026-03  ucl-stack/2025-05  ucl-stack/2026-03  userscripts/2025-05  userscripts/2026-03  

    ------------------------------------------------- /apps/hpc-modulefiles/kathleen/apps --------------------------------------------------
    comsol/6.4-chemeng  comsol/6.4-eee  crystal23/1.0.1/intel-2021.13.1  gulp/6.4/gcc-12.3.0  star-ccm+/13.06.012  

    ------------------------------------------------ /apps/hpc-modulefiles/kathleen/bundles ------------------------------------------------
    r-4.5.2_bc-3.22 
```

  - If you don't see separate sections for the core, apps and bundles modules, if you log out and in again you will get the new layout.

    We intend to keep the current and previous stacks available and deprecate and then remove the oldest stack as we build more. You will receive notice of this.

    We are aware of NAMD issues and are still working on a different NAMD install. We are also waiting for new installers for various of the other licensed applications that belong to departments.

  - 2026-05-11 17:10 - **Kathleen 2026-03 software stack is now the default**

    `ucl-stack/2026-03` is now the default software stack on Kathleen. This means it will be loaded automatically in new
    login sessions and if you `module load ucl-stack` with no version included, you will get the 2026-03 version. 

    (If you have an existing login session, you will still see the older stack).

    You can still specifically load `ucl-stack/2025-05` for the time being, so jobs using it will not be interrupted. We
    will deprecate and then remove it as we add newer versions of the stack, so do update your jobscripts as you submit new jobs.

    The 2026-03 stack has more software available, including these:
    
    - openfoamplus 2112 and 2312 (module name `openfoam`)
    - paraview
    - R 4.5.2 and the corresponding bundle package `r-4.5.2_bc-3.22` with many R and Bioconductor packages included
    - VMD
    - Grace
    - GULP
    - glpk
    - CP2K 2025.2
    - CRYSTAL23
    - parallel
    - openbabel
    - ORCA 6.1.1

    Also available is `gaussian/g16-c01/nvhpc-24.9`

  - 2026-05-26 10:00 - **MPI issues on Kathleen; All nodes going into RHEL9 part of Kathleen in 2 weeks**

    We're aware of current MPI issues on Kathleen and will be applying a kernel patch to deal with them.
    (The issue is a temporary security mitigation for one of the root exploits recently released - it breaks
    certain types of MPI shared memory communications).

    **All nodes going into RHEL9+Slurm part of Kathleen**

    On **Tuesday 9 June** we will be draining all the nodes left in the old part of Kathleen for 8am. Jobs will
    only be scheduled if they can finish before then. We will then be migrating those nodes into the RHEL9 and
    Slurm part of Kathleen, currently accessible via `kathleen-ng.rc.ucl.ac.uk`. If you have not  tried the new
    part of Kathleen yet, please see [Kathleen new operating system and scheduler](https://www.rc.ucl.ac.uk/docs/Clusters/Kathleen/#new-operating-system-and-scheduler) for details.

    (We'll eventually be pointing the `kathleen.rc.ucl.ac.uk` address to the new portion but that will take a bit
    longer to be altered).

    **Outage on 27 June**

    The electrical testing that did not happen over Easter is now scheduled for 27 June and Kathleen will be fully
    down for that day, possibly the next day too. There will be no access and no jobs will be running. A full check
    of the underfloor piping will also take place then along with a final fix to the slow underfloor leak that previously
    had a temporary fix.

    The outage is listed at [Planned Outages](https://www.rc.ucl.ac.uk/docs/Planned_Outages/)

  - 2026-08-07 13:15 - **Kathleen ACFS upgrade outage on 18 or 19 August**

    There will be an outage for Kathleen on 18 or 19 August to upgrade the version of the filesystem software
    that the ACFS uses (ARC Cluster File System).
 
    - What is the ACFS?: https://www.rc.ucl.ac.uk/docs/Background/Data_Storage/#arc-cluster-file-system-acfs
    - How much space do I have on the ACFS?: https://www.rc.ucl.ac.uk/docs/Data_Management/#acfs-quotas
 
    Jobs will be drained for 8am on Tuesday 18 August and there will be no access to the login nodes. If the work is not
    going ahead that day, we will allow access and jobs again until the morning of Wednesday 19 August where the same
    restrictions will apply.
 
    If your jobs cannot complete before the drain they will remain in the queue and will be scheduled again after the outage
    is complete. You do not need to take any action.
 
    Apologies for the uncertainty, we have external engineers coming to do this work on a number of different systems and the
    exact date they are working on the part that will affect Kathleen is not fully determined so we need to drain for both days.
 
    This outage has been added at [Planned Outages](https://www.rc.ucl.ac.uk/docs/Planned_Outages/) and should show up shortly.

  - 2026-08-11 12:30 - **Kathleen ACFS upgrade outage postponed**

    This scheduled outage of the Kathleen cluster has been cancelled.

    There are some on-going issues with the back-up tape library system that we'd hoped would be fixed by this week,
    but aren't. Neither our folks nor IBM's want to risk upgrading the ACFS filesystem software without a back-up system
    holding current back-ups, so we're going to postpone this work.

    We'll let you know when we have new dates for this work.

  - 2026-08-14 09:10 - **Kathleen - Connection Issue**

    We’re aware there is an issue affecting connectivity to Kathleen. It appears to have begun yesterday evening around
    19:30 and Kathleen remains unreachable. Our infrastructure colleagues are traveling to the data centre this morning
    and we’ll send another message when the issue is resolved, or if there are any updates.

    Sorry for the unplanned outage.

  - 2026-08-14 09:42 - **Kathleen Outage - Update**

    Unfortunately, there has been a cooling failure to the pod in which Kathleen lives. There is an emergency call out to
    the folks who can enact the repairs but we don’t have a timeline for when the system will be operational. The entire
    system needed to be shut down so all running jobs were affected and will need to be resubmitted. Jobs pending in the
    queue should start when the cluster is up again, but please double check once you’re able.

    We’ll send an update when Kathleen is available again.

  - 2026-08-14 16:07 - **Kathleen Outage - Issue Resolved**

    Kathleen is back in production. Jobs appear to have resumed but please check yours to be sure, and for anyone who had
    a job running when the cluster went down you’ll need to resubmit.

  - 2026-08-27 10:50 - **Kathleen's filesystem was down this morning, now back up**

    This morning we found that the routers that connect Kathleen's filesystem to the rest of the cluster were off. This
    would have prevented new logins, caused running jobs to fail, and made existing sessions behave oddly as the filesystem
    was not present. They were powered back on at 9:40am and we are investigating why they were off and if we can prevent this
    happening again.

    They powered off at 6:25am.

    Jobs are now running normally again. (If there is an ongoing datacentre issue affecting Kathleen we might need to stop jobs.
    As of now we are not aware of one).

  - 2026-09-10 12:30 - **Network Modernisation outage for Young, Michael, Kathleen on 15 Sept**

    The Network Modernisation outage to replace central UCL switches that was previously postponed has been rescheduled for
    **Tuesday 15 September**.

    The outage is expected to be completed within that day, but if it takes longer it may extend into Wednesday 16 September.

    We will be draining jobs on the clusters so that they will only start if they can complete before the outage, or else they will
    wait in the queue until it is over and they can be scheduled again. You do not need to take any action.

    There will be no access to the clusters when the switches are being swapped out. Young and Kathleen should have short outages
    as only one switch needs swapping, while Michael will take longer.

  - 2026-09-15 12:45 - **Login node access available again**

    Login node access is available again on Young and Kathleen. 

    We have been updating the version of Slurm during the outage. We are still rolling out compute node updates, so jobs will not
    begin running again until later today.

  - 2026-09-15 16:05 - **Jobs running**

    Jobs are enabled on Kathleen and have begun running.

    You can currently log in to `login01`, `login02` and `kathleen.rc.ucl.ac.uk` and these take you to the same nodes as `login21`,
    `login22` or `kathleen-ng.rc.ucl.ac.uk`, which appear to not currently be directing correctly. We're checking what changed with
    the newer set of addresses.

    (You may need to delete the previous entry for `login01`, `login02` and `kathleen.rc.ucl.ac.uk` in your `.ssh/known_hosts` as
    detailed at https://www.rc.ucl.ac.uk/docs/howto/#remote-host-identification-has-changed).

- 2026-10-12 17:20 - **Myriad and Kathleen GPFS upgrade outage for ACFS around 20 Oct**

    The Myriad and Kathleen outage that was previously scheduled for 18-19 Aug and 20-21 Aug has been rescheduled to
    happen sometime between 20-23 October.

    This outage is to upgrade the version of the filesystem software that the ACFS uses (ARC Cluster File System).

    - What is the ACFS?: https://www.rc.ucl.ac.uk/docs/Background/Data_Storage/#arc-cluster-file-system-acfs 
    - How much space do I have on the ACFS?: https://www.rc.ucl.ac.uk/docs/Data_Management/#acfs-quotas 

    We are draining jobs on both clusters for the morning of Tuesday 20 October. If the work is happening later in the
    week, we will allow jobs to start again and drain it for the correct day. 

    During the outage there will be no access to the login nodes and no jobs will be running. Jobs will remain in the
    queue and will start running again once we allow them to. You do not need to take any action.

    Apologies for the uncertainty, external engineers are carrying out the work and we do not know precisely which days
    they will be working yet. We will let you know as soon as we do.

    The outage is listed at https://www.rc.ucl.ac.uk/docs/Planned_Outages/ and this update will be added to https://www.rc.ucl.ac.uk/docs/Status_page/ shortly.

  - 2026-10-19 16:21 - **Outage moved to Weds 21 Oct**

    The Myriad and Kathleen outage for the ACFS software upgrade will not be happening on Tues 20 October. You will still
    be able to access the clusters on Tuesday and jobs will be running. (Sorry for the late notice, this is about external
    engineer availability).

    Jobs are being drained for the morning of **Weds 21 October** now.

  - 2026-10-20 10:35 - **Myriad and Kathleen GPFS upgrade outage for ACFS rescheduled to next week**

    The engineers are still not available and the outage for the ACFS software upgrade is being postponed until next week.

    We will be draining jobs on Myriad and Kathleen for Tuesday 27 October at 8am. Again, we are not sure precisely which
    day that week the ACFS work will happen, so the outages will move again if necessary. The day that they are happening,
    no jobs will be running and you will not be able to log in.

    Myriad is still having the outage tomorrow to give you access to Myriad-ng.

    Kathleen has no outage this week.

    Sorry again for the unpredictability.

  - 2026-10-26 10:00 - **Myriad and Kathleen problems; ACFS outage update**

    On Friday evening, Kathleen's mount of the ACFS started hanging. This caused the login nodes to hang, so new logins would
    have failed. At that point, the mount from the compute nodes was still ok, and jobs kept running. Later on, it also failed
    from the compute nodes.

    On Saturday in the very early morning, the mounts of the ACFS and RDSS (including biomed) on Myriad also hung, affecting the
    login nodes and all the compute. Compute nodes were failing job startup checks as a result, so jobs were cycling between `Rr`
    and `Rq` and not able to start properly.

    The RDSS and ACFS issues are ongoing.

    They are currently unmounted from all the login nodes, so you can log in, but not see the ACFS or RDSS.

    The compute nodes still have hanging mounts so cannot start jobs. We have put user holds on all jobs on Myriad and Kathleen.
    On Myriad they will show as having a `h` in the status, on Kathleen they show as `JobHeldUser`.

    We still have the scheduled ACFS outage from tomorrow. 

    **We plan to avoid a full outage for the ACFS work**

    What we intend to do is to unmount the ACFS from all compute nodes. This will mean that jobs that don't use the ACFS will be
    able to run, but jobs that use the ACFS will not. Once this is done, we will tell you, and at that point you will be able to
    remove the holds from your jobs that don't use the ACFS, and those jobs will run. We will keep it this way throughout the
    ACFS work - so there will not be another full outage due to the ACFS this week, and jobs using only Myriad's or Kathleen's
    parallel filesystem will be able to run fine.

    We will give you instructions on how to remove the holds once the compute nodes are ready to successfully run jobs. 

    Right now, please leave your jobs in the queue and do not do anything.

  - 2026-10-26 11:30 - **Myriad and Kathleen jobs can be released**

    Myriad and Kathleen are ready for you to release job holds, if your job doesn't use the ACFS.

    Please leave jobs that need to use the ACFS in the queue as it is not accessible and if you release them they will fail.
    (If they are using files in the ACFS directory in your home, they are using the ACFS).

    **On Myriad:**

    - `qrls $JOB_ID` (eg `qrls 12345`) will release the job with that ID.
    - `qrls` followed by a space-separated list of job IDs will release that list of jobs, eg `qrls 12345 12346 12347`
    - `qrls all` will release the holds on all your jobs.

    **On Kathleen:**

    - `scontrol release` followed by a job ID or comma-separated list of job IDs will release those jobs, eg `scontrol release 12345,12346,12347`

  - 2026-10-29 11:20 - **ACFS and RDSS are mounted from the login nodes on Myriad and Kathleen**

    Upgrades are continuing but we think it is safe to mount the RDSS and ACFS from the Myriad and Kathleen login nodes again.
    They are still not mounted from the compute nodes.

    This means if you have an RDSS space (Research Data Storage Service), it is accessible from `/rdss` or `/biomed`.

    The ACFS directory in your home will work again, and also the full address at `/acfs/users/username`.

    Jobs still cannot access the ACFS.

    If there are any issues with the mount points for these, they will cause hangs on the login nodes only and will not affect
    the currently running jobs. If this happens, we can unmount them again from the login nodes.

  - 2026-11-03 14:25 - **Loss of external connectivity on 14 Nov, jobs will be held on 13 Nov**

    UCL network modernisation work will cause a loss of external connectivity from all clusters on Saturday 14 November.

    This means that jobs that run completely internal to the cluster should be able to continue, but anything that needs to
    connect to something else will not be able to for at least part of the day and there will be no login access when
    connectivity is down.

    To prepare for this, we will unmount the ACFS and RDSS from Myriad and Kathleen on Friday 13 November and put holds on
    all jobs again. 

    If your job does not use the ACFS or any other external resource, including license managers or needing to download software,
    you can release the holds on Friday, any parts of Saturday where you have access or on Sunday.

    We will make the RDSS and ACFS available again from Myriad and Kathleen on Monday 16 November and release the remaining holds.

    **On Myriad SGE:**

    - `qrls $JOB_ID` (eg `qrls 12345`) will release the job with that ID.
    - `qrls` followed by a space-separated list of job IDs will release that list of jobs, eg `qrls 12345 12346 12347`
    - `qrls all` will release the holds on all your jobs.

    **On Kathleen and Myriad-ng:**

    - `scontrol release` followed by a job ID or comma-separated list of job IDs will release those jobs, eg `scontrol release 12345,12346,12347`

#### Latest on Kathleen

  - 2026-11-04 13:35 - **Loss of external connectivity on 14 Nov postponed**

    The proposed UCL network modernisation outage of 14 November has now been postponed until next month, date to be confirmed.

    Nothing will be happening on 13-14 Nov now.

  - 2026-11-04 14:25 - **Security updates being run on Kathleen, Myriad-ng, Young-ng today**

    We have some security updates and a minor Slurm update to roll out on the RHEL9 clusters (Kathleen, Myriad-ng,
    Young-ng). The security updates need applying as soon as possible, so we will be doing this today.

    The login nodes will be rebooted one at a time and there will be console messages explaining what is happening
    if you are logged in to that one, with plenty of notice.

    The compute nodes will have a rolling reboot, so after jobs finish on each one they will reboot and pick up the
    updated system image.

    There will not need to be an overall outage of the clusters.

    If anything does temporarily time out, it should be available again shortly.

### Young

  - 2023-10-26 14:50 - We seem to have a dying OmniPath switch in Young. The 32 nodes with names 
    beginning `node-c12b` lost their connection to the filesystem earlier. Powercycling the switch 
    only helped temporarily before it went down again. Those nodes are all currently out of service 
    so new jobs will not start on them, but if your job was running on one of those when the two 
    failures happened those jobs will have failed.

    (You can see in `jobhist` what the head node of a job was, and the .po file will show all the 
    nodes that an MPI job ran on).

  - 2024-01 Parallel filesystem soon to be replaced.

  - 2024-01-03 12:30 Filesystem issues on Young: temporary hangs, running but degraded 

    We've just had two periods today where Young's filesystem would have hung - hopefully briefly 
    enough that operations in progress will have continued after it recovered.

    We failed over from one server to the other and back again. 

    Young's filesystem is more at risk than usual right now since we have some failed disks and 
    one area (one Object Store Target) is degraded. We have stopped new data from being written 
    there and are migrating the existing data to the rest of the filesystem. 

    The filesystem is still working and Young is still running jobs. We do not need you to take 
    any action at present, but things may be running more slowly while this completes.

  - 2024-09 Young's new filesystem is being readied for service.

#### Young new filesystem

  - 2024-09-27 - Young and Michael outage for new filesystem on Mon 7 Oct - action required

    We will be replacing the two filesystems on Young and Michael with one new filesystem on 
    **Monday 7 October 2024**. 
 
    Both clusters will go into maintenance on Monday 7 Oct 2024 from 09:00am. Logins will not be 
    possible until the maintenance is finished. Any jobs that won’t finish by the start of the 
    maintenance window will stay queued. We aim to finish the maintenance within one day, so that 
    you can access the clusters again on Tues 8 Oct.

    **Single login node outages between 2-4 Oct**

    From 2-4 October, Young `login02` and Michael `login11` will each be out of service for a day 
    during this period for testing updates before the filesystem migration. There will be no 
    interruption to jobs or logins to the general addresses `young.rc.ucl.ac.uk` and 
    `michael.rc.ucl.ac.uk`. If you are on `login02` or `login11` at the time, you may see a message 
    that it is about to go down for reboot, and if you have a tmux or screen session on that login 
    node then it will be terminated. You will be able to log back in and be assigned to the other 
    login node, Young `login01` or Michael `login10`.
 
    **Why the change:**
 
    * Young's filesystem is running on aging and error-prone hardware, and suffers from performance 
      issues, especially for interactive work on the login nodes. The new Lustre should provide a 
      vastly better experience.
    * Michael's filesystem is old and replacement parts are no longer available.
    * The new filesystem is a HPE ClusterStor Lustre filesystem and will enable both machines to keep 
      running in a supported and maintainable manner.
 
    **After the maintenance, you have the following storage locations:**
 
    * `/home/username`: your new home directory on the new Lustre; backed up
    * `/scratch/username`: your new scratch directory on the new Lustre; not backed up
    * `/old_lustre/home/username`: your old home directory on the old Lustre; read-only
    * `/old_lustre/scratch/username`: your old scratch directory on the old Lustre; read-only

    If you currently have accounts on both Young and Michael, you will need to log into Young to 
    see Young's `old_lustre` and into Michael to see Michael's `old_lustre`, but your home and 
    Scratch will be the same on both, and the data you copy into it will be visible on both.

    **Quotas**

    On the new filesystem we are able to set separate home and Scratch quotas. 

     * Home: 100G, backed up
     * Scratch: 250G by default

    Previously the default quota was 250G total.

    If you have an existing non-expired quota increase, we will increase your Scratch quota on 
    the new filesystem to this amount. If you find you need an increased Scratch quota, you can 
    run the `request_quota` command on either cluster and it will ask you for some information and 
    send us a support ticket.
 
    **What you will need to do (after the maintenance):**
 
    * After login, you will notice that your new home and scratch directories are mostly empty. 
      Please copy any data you need from your old home and scratch directories under `/old_lustre` to 
      the appropriate new locations. Your existing SSH keys will all have been copied in so that you 
      can log in. You can do this copy on the login nodes.
        - E.g. `cp -rp /old_lustre/home/username/data /home/username` will recursively copy with 
          preserved permissions your old `data` directory and everything in it into your new home.
    * You have **three months and one week** to copy your data. After this, the `/old_lustre` will 
      become unavailable.
    * Your queued jobs will be held (showing status `hqw` in qstat) and won’t start running 
      automatically, as their job scripts will likely refer to locations on `/lustre` which won’t 
      exist until you have copied over the data. After you have copied the data that your jobs 
      need to the new Lustre, you can release the hold on your queued jobs.
        - E.g. `qrls $JOB_ID` will release a specific job ID, and `qrls all` will release all your jobs.
        - Released array jobs will have the first task in status `qw` and the rest in `hqw` - this is normal.
    * Depending on the amount of data, the copying may take some time, especially if you have many 
      small files. If you wish to archive some of your data, consider creating tar archives straight 
      away instead of copying data recursively.
        - E.g. `tar -czvf /home/username/Scratch/myarchive.tar.gz /old_lustre/home/username/data` will 
          (c)reate a g(z)ipped archive (v)erbosely in the specified (f)ilename location. The contents 
          will be everything in this user's old `data` directory. 
 
    Further reminders will be sent before the `/old_lustre` locations are removed on **14 January 2025**.

    **Terms & Conditions update**

    We have updated our [Terms and Conditions for all services](https://www.rc.ucl.ac.uk/docs/Terms_and_Conditions/) 
    - please take a look. It now defines our data retention policies and when we can access your data, 
    among other things.
  
 
    These outages are listed on [Planned Outages](https://www.rc.ucl.ac.uk/docs/Planned_Outages/). 
    The information above will also be copied into the https://www.rc.ucl.ac.uk/docs/Status_page/ 
    sections for Young and Michael.
 
    Please email rc-support@ucl.ac.uk with any queries. 

    If you are no longer using Young or Michael and wish to be removed from these mailing lists, 
    email us confirming that we can delete your accounts and we will do so and remove you from the lists.

  - 2024-10-07 11:00 - **Delay in returning Young GPU nodes to service**

    In addition to the above, there may be a delay in allowing the GPU nodes in Young to run jobs again - 
    we need to rebuild the existing GPU software for those, to have it on an architecture-specific section 
    of our software stack. This will result in GPU jobs remaining in the queue while we complete this. I 
    would expect this to be complete by Wednesday or Thursday but will keep you updated.

  - 2024-10-08 13:30 - **Logins are enabled.**

    Logins are enabled again.

    We're continuing to rebuild the GPU applications on Young.

  - 2024-10-09 17:00 - **GPU nodes are enabled, plus FAQ**

  The GPU applications are rebuilt so we have re-enabled jobs on the GPU nodes. Please let us know if you 
  encounter any issues or if we have missed something.

  We found that we hadn't synced keys across for users created after 26 September so they could not log in 
  - this was sorted out at 10:20am today. It affected mmm1457 to mmm1463 on Young.

  **Some frequently-asked questions about the filesystem update:**

  1. Where is my old `.bashrc`? & Why are my jobs failing with module errors now?

     This is in `/old_lustre/home/username/.bashrc` 

     It begins with a dot and is a hidden file so will only show up with `ls -a` rather than `ls`. You can 
     copy this across into your current home again. You may have put module load and unload commands in it, 
     so are now getting module conflicts when your jobs run since the modules are the default ones.

     Note that this also applies to other hidden files or directories you may have, like `.condarc` and `.python3local`.

  2. Do I need to copy my data in a job?

     No, you can do the copy on the login nodes. It can cause a lot of I/O usage on the login nodes so you 
     could also do it in a job if you wanted or if you noticed that it was going slowly, but using the login 
     nodes for this is allowed.

  3. I need more than the 100G home quota and 250G Scratch quota for my data, what do I do?

     Home is your backed-up area and is limited in size. Scratch is not backed up and also not deleted and we 
     can give you more space there. Run the `request_quota` command and it will ask you a few questions and send 
     us the request. We migrated all quota increases that were made within the last 12 months to Scratch 
     increases and did not migrate older ones. This allows us to make sure that the quota increases are current 
     and still needed. We are processing the new requests.

  4. Where should I write large temporary data during my jobs?

     Into Scratch. As above, you can request a larger quota if you need one. (If you are using the GPU nodes, 
     you can use `$TMPDIR` and request it with `#$ -l tmpfs=20G` for example, but the GPU nodes are the only 
     ones with local disks so everything else needs to be in Scratch).

  - 2024-09-04 15:10 - UKRI survey, new HBM nodes and GPU node driver updates

    **EPSRC Large Scale Facilities - User survey**

    [EPSRC Large Scale Facilities survey](https://engagementhub.ukri.org/epsrc-researchinfrastructure/lsfusersurvey/consultation/intro/)

    Please can you fill in this survey that EPSRC are running on all their Large Scale Facilities - it 
    includes events run by facilities as well as accessibility of the remote service itself, so if you 
    attended the MMM Hub Conference last week and didn't fill it in at the end, please consider it now.

    **New High Bandwidth Memory nodes**

    We have 32 new high bandwidth memory nodes in Young, each with 64 cores, 503G usable memory and 3.5T 
    available to be requested as tmpfs in your job.

    They are currently configured in cache mode, where the HBM functions as a memory-side cache for the 
    contents of the DDR memory. This should allow all applications to take advantage of it without needing 
    to be specifically configured to use it. 

    Please try this out with your applications and let us know how it is working and whether you see an 
    improvement. We have one VASP test case at present and would like to build up suitable test cases 
    with other applications, including more specific ones with VASP. Especially if you already know you 
    have been running up against memory bandwidth limitations, please contact us at rc-support@ucl.ac.uk 
    - if you have test cases and tell us where on the filesystem they are, we can get them from you. 
    After we upgrade the operating system on the cluster we will be testing other HBM modes as well, which 
    can have a greater impact if the application is aware of it.

    We will also be using this information to inform future hardware purchases for the MMM community so any 
    feedback, positive or negative, you have on these nodes would be gratefully received.

    [Information about the nodes and how to use](Clusters/Young.md#high-bandwidth-memory-nodes)

    You will need to request these nodes explicitly in your jobscripts with `#$ -ac allow=W`

    The [Maximum job resources](Clusters/Young.md#maximum-job-resources) and 
    [Node types](Clusters/Young.md#node-types) tables are also updated.

  - 2025-01-14 11:10 Extension to availability of `/old_lustre` on Young until **9am on Tues 28 Jan**

    We've had multiple requests from people who have been unable to retrieve their data from Young's 
    old_lustre in time for the removal of the filesystem today, so we are extending the deadline for 
    two weeks.

    The old filesystem on Young will be unmounted shortly after **9am on Tuesday 28 January**.

    There have been some questions about ways to transfer files in chunks if your transfers are being 
    interrupted, without repeating copying the same files - you can use `rsync` for this as it can 
    resume incomplete copies by running again, and if you use the `-a` option ("archive") it retains 
    many of the file properties, including e.g. timestamps.

    > Use archive mode (recursively copy directories, copy symlinks without resolving, and preserve 
    > permissions, ownership and modification times):
    >
    >   `rsync -a|--archive path/to/source path/to/destination`

    (This shows that you can use `-a` or `--archive` as the option passed in).

    Alejandro Santana-Bonilla (KCL) also created a script for copying your first 10 (or other number) 
    directories, then second 10 and so on, if that is useful to you: 

    * [old_lustre_folders script](https://github.com/kcl-tscm/Young_instructions/tree/main/old_lustre_folders)

  - 2025-10-28 12:10 - **Young full outage on 11-12 November and RHEL9 upgrade plans**
    
    On next maintenance day, Tuesday 11 November, we will be having a full outage of Young from 8am. It
    has a risk of overrunning into 12 November as well.

    We are going to be sorting out the high availability setup on Young's management nodes in preparation
    for the future RHEL9 and Slurm environment.

    There will be no access to Young during this time, and no jobs will be running. Jobs that would not
    complete in time before the outage will stay in the queue until after the outage, when they will run normally.

    **RHEL9 upgrade plans**

    We currently plan to give you access to an upgraded "new Young" environment running Red Hat Enterprise Linux 9
    with Slurm as the scheduler and containing half of Young's hardware during January 2026. The other half of
    Young will stay on the current environment for a transition period so you will have some time to complete
    current work and move over to the new environment. We will also be continuing to install new software during
    this time. This planned time period is dependent on work being completed over the next couple of months and
    we will update you nearer the time.

  - 2026-01-22 17:30 - **Upgraded Young section now available for testing**

    An upgraded portion of Young is now available, with RedHat Enterprise Linux 9 as the operating system and Slurm as the scheduler.

    To access, ssh in to the upgraded login nodes like this (there is login21 and login22 available):
    ```
    ssh -J <your_user_id>@young.rc.ucl.ac.uk <your_user_id>@login21
    ```

    We have updated documentation at

    * https://www.rc.ucl.ac.uk/docs/Clusters/Young/ - contains info on the current split state and links to the following.
    * https://www.rc.ucl.ac.uk/docs/Supplementary/Slurm/ - has the Slurm commands
    * https://www.rc.ucl.ac.uk/docs/Supplementary/Slurm/#specifics-of-using-slurm-on-young - on that same page has more specific-to-Young parts
    * https://www.rc.ucl.ac.uk/docs/Supplementary/Slurm_Example_Jobscripts/ - has a couple of example jobscripts
    * https://www.rc.ucl.ac.uk/docs/Supplementary/Slurm_Example_Jobscripts/#examples-for-young - has some more specific-to-Young examples

    The new software stack is provided by the ucl-stack/2025-12 module, and we have a new default-modules/2025-12
    that should also be loaded by default. We have made a change to the top of everyone's .bashrc to make sure that
    the different default-modules are set appropriately on both old and new Young.

    There are no paid allocations yet, these will be coming in future. Just now, all jobs will be submitted under the
    default project.

    We do not currently have screen installed - we do have tmux.

    Over the next few weeks we expect to be installing more software, fixing any issues and updating the documentation further.

    We will be adding more nodes into new Young in February.

    Please give us feedback on things that don't work or need more documenting!

  - 2026-02-24 10:20 - Young currently down - issue with routers

    Young is currently down - there was a cooling failure in the datacentre that caused some of Young's routers to shut down.
    We have people going to investigate and will update you when we know more.

    You will not be able to log in and jobs that were running will have failed.

  - 2026-02-24 15:55 - Young running again

    Young has been back up and running jobs since 2pm. We believe we have identified the root cause, but it is not fixed at
    present and so the issue may reoccur. We will be talking to the datacentre team about what can be done. 

  - 2026-03-02 09:50 - Young currently down - issue with routers

    Young is currently down - we can see there was a temperature spike shortly before 8pm on Sunday and the routers shut
    down as a result. We will be checking if the cause was the same as last week or something different and then bringing
    the cluster back up.

  - 2026-03-03 16:20 - **Update on Young**

    An update on Young: the cause of the problems has been the water-cooled doors on the cabinets - more specifically,
    leaks in the pipes and hoses carrying coolant to them. 

    Tomorrow we are expecting a replacement door to arrive and be fitted for the cabinet that the routers are in. They
    have been running without a door since 12 February, which would normally be ok for them as long as no other overheating
    issues are happening nearby - but on 24 Feb and 1-2 March there were other overheating issues nearby. 

    Assuming the door replacement goes ahead as scheduled and everything is at normal temperature afterwards, we should be
    able to bring Young back into service after the works tomorrow, minus one cabinet of standard nodes that also needs a new
    door. That cabinet had a serious leak with its door on Sun/Mon that triggered a shutdown of the coolant to it and its
    adjacent cabinets, and this caused the current overheating and shutdown of the whole cluster.

    **Further work in a few weeks**

    We expect to need a one-day outage and full shutdown in a few weeks for a permanent fix to the February 24 issue, which was
    a slow underfloor leak that currently has a temporary fix. It requires draining the coolant so needs a full outage. We will
    let you know when that is scheduled.

    **Easter electrical work**

    We expect there to also be an outage during Easter for annual electrical testing in the datacentre but do not have dates
    for this yet. 

    The planned outages are listed at [Planned Outages](https://www.rc.ucl.ac.uk/docs/Planned_Outages/) and will be updated
    as well when we have dates.

    **New Young login nodes**

    Once Young is back up, we have a proper external address for the login nodes in the new portion now, so you will be able to log
    directly into `young-ng.rc.ucl.ac.uk` and not need to jump through the current login nodes to access it. [Young new OS and scheduler](https://www.rc.ucl.ac.uk/docs/Clusters/Young/#new-operating-system-and-scheduler)

  - 2026-03-05 09:40 - **Young running again**

    The door replacements went ahead successfully and jobs were running again by around 18:00 last night. 

    The further planned outages are listed at [Planned Outages](https://www.rc.ucl.ac.uk/docs/Planned_Outages/) and will be
    updated as well when we have dates.

    **New Young login nodes**

    We have a proper external address for the login nodes in the new portion now, so you will be able to log directly into
    `young-ng.rc.ucl.ac.uk` and not need to jump through the current login nodes to access it. [Young new OS and scheduler](https://www.rc.ucl.ac.uk/docs/Clusters/Young/#new-operating-system-and-scheduler)
    
    We intend to move more nodes into the new portion of Young next week, so do try it out. Reminder: there is no Gold equivalent
    available there yet.

  - 2026-03-11 12:50 - **GPU node move happening on Tues 17 March; More nodes going into Slurm part of Young tomorrow**

    The previously-postponed moving of the second half of the GPU nodes will be going ahead on Tuesday 17 March. Nodes
    `node-x12t-001` and `003` in current Young and `002` in the new Young portion will be drained, physically moved into another
    cabinet and re-enabled. You do not need to take any action, there will just temporarily be fewer GPU nodes available.

    We are moving one of our routers at the same time so they are not both in the same cabinet. Young will be running as
    normal but at risk during Tues 17 March if anything goes wrong with the other router since we will be lacking redundancy
    during the move. This will be updated on [Planned Outages](https://www.rc.ucl.ac.uk/docs/Planned_Outages/) shortly.

    Also a reminder that more nodes are being added in to the Slurm part of Young tomorrow so do try using it if you haven't yet:
    for access and the differences in Slurm jobscripts and commands see [Young new operating system and scheduler](https://www.rc.ucl.ac.uk/docs/Clusters/Young/#new-operating-system-and-scheduler).

    We are working on adding more licensed software back to the Slurm side.

  - 2026-04-21 10:50 - **Young-ng - High Memory Nodes**

    There are now two high memory nodes over on the RHEL9 side of Young, available to run jobs.
    One is a Y-type node with 1.5 TiB RAM and the other a Z-type node with 3.0TiB RAM. For details
    on Young node types, please see the following page in our documentation:
    [Young nodetypes](https://www.rc.ucl.ac.uk/docs/Clusters/Young/#node-types)

    For information on how to access the RHEL9 portion of Young, along with details on using the new scheduler
    (Slurm): [Young new operating system and scheduler](https://www.rc.ucl.ac.uk/docs/Clusters/Young/#new-operating-system-and-scheduler)

    Finally, here is an example script showing how to submit a job which would run on one of the high memory nodes:
    [High memory node jobs](https://www.rc.ucl.ac.uk/docs/Supplementary/Slurm_Example_Jobscripts/#high-memory-node-jobs)

  - 2026-05-26 10:20 - **MPI issues on Young; Outage on 27 June**

    We're aware of current MPI issues on Young and will be applying a kernel patch to deal with them.
    (The issue is a temporary security mitigation for one of the root exploits recently released - it breaks
    certain types of MPI shared memory communications).

    **Outage on 27 June**

    The electrical testing that did not happen over Easter is now scheduled for 27 June and Young will be fully down
    for that day, possibly the next day too. There will be no access and no jobs will be running. A full check of the
    underfloor piping will also take place then.

    The outage is listed at [Planned Outages](https://www.rc.ucl.ac.uk/docs/Planned_Outages/)

    **Energy usage of jobs**

    This is an occasional reminder that we have power monitoring data for jobs that were run on Young and can provide
    this on request for specific jobs IDs or time periods: [energy usage of jobs](https://www.rc.ucl.ac.uk/docs/Clusters/Young/#energy-usage-of-jobs)

    **Please do not try out proof of concept exploits on the cluster**

    I'm sure the vast majority of you would never consider doing this, but there have been many local root exploits
    released over the past weeks and likely to be more. Please do not run the proof of concepts of the exploits on
    any clusters you have access to, for any reason. This is against institutional Terms of Service, could fall afoul
    of the Computer Misuse Act, and at UCL our Information Security Group has tracking that identifies the existence of
    these and when they are run. We are doing our best to keep the clusters secure for your use. If you have any concerns
    about whether systems are vulnerable or not, please ask the teams that run them rather than testing it yourself.

  - 2026-07-20 11:15 - **More GPU nodes moving to Young-ng; Young-ng info**

    **GPU nodes**

    Currently there is one GPU node in Young-ng and five in Young, and the one in young-ng is having an issue where it will
    not power on. We will now move across another two so there are three in each part of Young.

    We will then move the final three GPU nodes to Young-ng in two weeks, around 4 August. All current GPU use is Free so this
    will give everyone access to the newer software on the GPU nodes and having them all in one place will help with the queues.
    If you are using GPUs and haven't had a look at Young-ng yet, please do so.

    **Young-ng access**

    Everyone with a Young account can also access the new RHEL9 + Slurm part of Young via `young-ng.rc.ucl.ac.uk`, or `login21`
    and `login22.young.rc.ucl.ac.uk`.

    Your home directory is the same so your ssh keys are already there.

    There is only free use on Young-ng at present, so there are no Gold-style allocations there. Gold is currently only available
    on the old half of Young. Job priority on Young-ng at present is managed by Slurm's per user fair share. (We will be adding
    priority allocations but they are still in development).

    - Info and links to example Slurm jobscripts: [Young new operating system and scheduler](https://www.rc.ucl.ac.uk/docs/Clusters/Young/#new-operating-system-and-scheduler)

    Young-ng currently contains 202 standard type-C compute nodes, 16 type-W HBM nodes, one type-Y high memory node, one type-Z
    very high memory node, and the single type-X GPU node.

    The old half of Young has 302 type-C compute nodes, 16 type-W HBM nodes, two type-Y high memory nodes, two type-Z very high
    memory nodes, and the five type-X GPU nodes that are going to be moved in two stages.

    **Software stack on Young-ng**

    We are soon going to deploy the next version of the Spack software stack on Young-ng. It has some additional applications,
    some new versions of existing applications and some updates to the GPU stack. We will first make it available but leave the
    current one as the default, then make the new one the default 1 month later. The `ucl-stack/2025-12` will remain there for the
    time being so you can still choose to use it if you need to.

  - 2026-08-04 12:30 - **Young-ng temporary scheduler issue fixed; all GPU nodes moved**

    For about an hour you will have been getting errors like this when running Slurm commands on young-ng:

    `slurm_load_jobs error: Socket timed out on send/recv operation`

    Slurm is now back and you can submit jobs and query the queue again.

    We caused this when adding the three GPU nodes over into Young-ng and are investigating what went wrong.

    There are now no GPU nodes in the old half of Young. If you have GPU jobs still in SGE's queue from before, these will never run.

  - 2026-08-06 09:58 - **Temporary disruption to external connections from Young's compute nodes**

    We need to reboot the gateway machine that traffic from the compute nodes goes out by. If your job is running
    completely internally to the cluster, this will not affect anything. If your job is connecting out to somewhere
    else on the internet (downloading, talking to a license server) then it will have a short period where it can't
    do that, and it might try again and recover or it might fail as a result.

    This affects the compute nodes in both the old and new halves of Young.

    We need to do this straight away as some nodes can't reach the gateway and so are failing startup checks and not
    accepting jobs. It may also already be affecting some compute nodes that are running jobs if they lost connection to
    it after the job started.

    The bulk of jobs on Young should not be affected and will keep running as normal.

  - 2026-08-06 11:45 - **Ongoing issue on SGE side of Young only**

    The Slurm side of Young is fine, but the old SGE side is not happy after that and SGE has some jobs stuck in
    transfer status (Rt) and some it is continually trying to schedule but are being bounced back off the nodes.

    We are temporarily stopping new jobs from starting in SGE until we have sorted out the underlying issue and they
    are able to start successfully. They will stay in the queue for now and will be scheduled again once this is sorted. 

  - 2026-08-06 14:55 - **Problem resolved**

    This is sorted out now and new jobs have started again on the old half of Young.

    The SGE execution daemons that run on each node were disrupted and needed restarting. The empty compute nodes
    needed rebooting and SGE's qmaster needed restarting. New jobs then began being accepted properly.

    We then also had to clean up the jobs in Rt status as they were not automatically being tidied up. There are still
    a couple of those left.

  - 2026-08-14 09:15 - **Young - Connection Issue**

    We’re aware there is an issue affecting connectivity to Young. It appears to have begun yesterday evening around
    19:30 and Young remains unreachable. Our infrastructure colleagues are traveling to the data centre this morning
    and we’ll send another message when the issue is resolved, or if there are any updates.

    Sorry for the unplanned outage.

  - 2026-08-14 09:54 - **Young Outage - Update**

    Unfortunately, there has been a cooling failure to the pod in which Young lives. There is an emergency call out
    to the folks who can enact the repairs but we don’t have a timeline for when the system will be operational.
    The entire system needed to be shut down so all running jobs were affected and will need to be resubmitted. Jobs
    pending in the queue should start when the cluster is up again, but please double check once you’re able.

    We’ll send an update when Young is available again.

  - 2026-08-14 16:10 - **Young Outage - Issue Resolved**

    Young is back in production. Jobs appear to have resumed but please check yours to be sure, and for anyone who
    had a job running when the cluster went down you’ll need to resubmit.

  - 2026-08-19 14:15 - **Young RHEL9 - New Software Stack**

    A new version of the software stack is available on the RHEL9 portion of Young. It is available via the
    `ucl-stack/2026-04` module. The `2025-12` stack will remain the default until Tuesday 08 September 2026, at which
    time the `2026-04` stack will be loaded by default when you log in. Please use these next few weeks to test the
    new stack and send us any issues you encounter at rc-support@ucl.ac.uk.

    We’ve added logic to the `default-modules` and `ucl-stack` modules so there can’t be cross-talk between the software
    stacks, it will give you a helpful error message, but please perform a module purge before you load the new stack, e.g.:

    `module purge`
    `module load ucl-stack/2026-04`

    The following has been added in 2026-04:

    * castep/23.1
    * castep/25.12
    * castep/26.11
    * cmdstan/2.30.1
    * cp2k/2025.2-openmpi-cuda
    * cp2k/2025.2-openmpi
    * cuda/12.9.1
    * cuda/13.3.0
    * dbcsr/2.8.0-openmpi-cuda
    * emacs/29.4
    * gdal/3.10.0
    * geos/3.13.0
    * ghostscript/10.03.1
    * glpk/5.0
    * gmt/6.4.0
    * grace/5.1.25
    * graphicsmagick/1.3.43
    * gromacs/2024.3-cuda
    * imagemagick/7.1.1-39
    * intel-oneapi-compilers-classic/2021.13.1/oneapi-2024.2.1
    * jags/4.3.2
    * jq/1.7.1
    * lammps/20240829.1-openmpi-cuda
    * libwebp/1.4.0
    * libxcursor/1.2.2
    * mpi/openmpi/4.1.6/intel-2021.13.1
    * namd/3.0.2
    * ncdu/1.22
    * nvhpc/26.3
    * nwchem/7.2.3
    * octopus/16.4-openmpi-cuda
    * octopus/16.4-openmpi
    * openbabel/3.1.1/gcc-12.3.0
    * openfoam/2112_220610-openmpi
    * openfoam/2312-openmpi
    * openfoam/2512-openmpi
    * orca/avx2-6.1.1
    * parallel/20240822
    * paraview/5.13.1-openmpi
    * pcre2/10.44
    * plumed/2.9.2-openmpi-cuda-pytorch
    * proj/8.1.0
    * py-torch/2.5.1-openmpi-cuda
    * r/4.5.2
    * udunits/2.2.28
    * vasp/6.6.1-intel-oneapi-mpi
    * vmd/2.0.0a8
    * xcb-util/0.4.1
    * xcb-util-cursor/0.1.4
    * xz/5.4.6

    Generally, if you see `cuda` in the name, it was built with support to run on the GPU nodes.

    The applications we weren’t able to install this time around, but are still on our list:

    * VASP 5.4.4 with VTST enabled
    * VASP 6.3.0 with WANNIER90
    * NVHPC VASP builds
   
    Here are links to our updated documentation:

    - https://www.rc.ucl.ac.uk/docs/Clusters/Young/ - contains info on the current split state and links to the following.
    - https://www.rc.ucl.ac.uk/docs/Supplementary/Slurm/ - has the Slurm commands
    - https://www.rc.ucl.ac.uk/docs/Supplementary/Slurm/#specifics-of-using-slurm-on-young - on that same page has more specific-to-Young parts
    - https://www.rc.ucl.ac.uk/docs/Supplementary/Slurm_Example_Jobscripts/ - has a couple of example jobscripts
    - https://www.rc.ucl.ac.uk/docs/Supplementary/Slurm_Example_Jobscripts/#examples-for-young - has some more specific-to-Young examples

    If you have any questions or need assistance, or would like to see any software added to the next
    iteration of the stack, please email us at rc-support@ucl.ac.uk.

  - 2026-08-26 16:18 - **Young - Outage**

    There’s been an issue that’s disconnected the filesystem from the nodes on Young. Unfortunately, this necessitated a
    shutdown of the compute and login nodes. Both Young and the RHEL9 portion of Young (Young-ng) are affected and all
    currently running jobs on the system have been killed and will need to be resubmitted once the system is up again.

    We’ll send out another communication once Young and Young-ng are available.

  - 2026-08-28 15:30 - **Young and Young-ng are partially back up**

    We've had the go-ahead to re-enable some parts of Young and Young-ng. Some nodes are still down because of leaks in the datacentre.

    In Young-ng, node-c12[cd] are available (standard compute nodes). These were enabled around 12:30 today.

    In Young, node-c12[mnop] are available (also standard compute nodes). These and login node access have just been enabled now.

    When we hear that the other nodes can be switched back on, we will do this. It is likely to be after the bank holiday at this point.

  - 2026-09-04 16:20 - **Many nodes in Young still down; GPU nodes in particular**

    There have been a few questions about access to nodes in general and GPU nodes in Young-ng being down.

    We still have many nodes down in both parts of Young because of the leaks on 26-28 Aug. We did have GPU nodes 004 and 006 up
    and running jobs in Young-ng since Friday 28 Aug, but they overheated and shut down around 15:53 yesterday.

    GPU nodes 001-003 are down because of the leaks, and 005 was down already because it needs repairs which we don't have an ETA for.

    Given there are ongoing issues in the datacentre, it looks like all the GPU nodes are going to be down until Monday at least.
    We will see if we can switch 004 and 006 back on then.

    The high memory (Y,Z) nodes in Young and in Young-ng are also all down for the same reason.

    Apologies for this. I know there is ongoing investigation in the datacentre but we don't have an answer yet for when we might be
    able to switch the originally affected set of nodes back on.

  - 2026-09-10 12:30 - **Network Modernisation outage for Young, Michael, Kathleen on 15 Sept**

    The Network Modernisation outage to replace central UCL switches that was previously postponed has been rescheduled for
    **Tuesday 15 September**.

    The outage is expected to be completed within that day, but if it takes longer it may extend into Wednesday 16 September.

    We will be draining jobs on the clusters so that they will only start if they can complete before the outage, or else they will
    wait in the queue until it is over and they can be scheduled again. You do not need to take any action.

    There will be no access to the clusters when the switches are being swapped out. Young and Kathleen should have short outages
    as only one switch needs swapping, while Michael will take longer.

    **Status of Young**

    There are still many nodes in Young that are down (including the GPU nodes), the datacentre is running quite hot and we are not
    able to switch them back on yet. The issues with cooling that required the nodes to be switched off are still ongoing and we do
    not presently have an ETA for a fix. It is somewhat due to age and wear on components of the cooling systems in that section of
    the datacentre and the lead times for getting replacements.

  - 2026-09-15 12:45 - **Login node access available again**

    Login node access is available again on Young and Kathleen. 

    We have been updating the version of Slurm during the outage. We are still rolling out compute node updates, so jobs will not
    begin running again until later today.

  - 2026-09-15 17:20 - **Jobs enabled on Young-ng**

    Jobs were re-enabled on Young-ng at around 16:15 and are running.

    We have had an internal miscommunication that meant that all the nodes were put into Young-ng when half of the non-gpu
    nodes should still be in the SGE side of Young. We are sorting that out now and re-draining the nodes from Young-ng. It
    will take a bit longer to restart SGE jobs as a result.

    My apologies, this change happened when a lot of people were on/had just come back from leave and I wasn't aware it had been
    planned.

    (We do still have a large number of nodes down due to the datacentre issues).

  - 2026-09-16 16:30 - **Status of nodes in Young and Young-ng**

    We've had a few questions about queues, so I thought I would give an updated list of which nodes are meant to be where in
    Young, and which are up and down so that you can choose where to submit jobs.

    **In SGE Young:**

    Nodes down:
    
    - node-c12h-[001-032]
    - node-c12i-[001-036]
    - node-c12j-[001-032]
    - node-c12k-[001-036]
    - node-c12l-[001-032]
    - node-y12q-[002-003]    highmem
    - node-z12r-[002-003]     highmem

    168 C nodes, 2 Y nodes, 2 Z nodes are down in old Young.

    Nodes being transferred back into old Young from Young-ng:

    - node-c12m-[001-036]
    - node-c12n-[001-032]
    - node-c12o-[001-032]
    - node-c12p-[001-032]
    - node-w12a-[017-032]     hbm

    That is 132 C nodes, 16 W nodes that are not currently there and running jobs, but will be transferred back once they are all empty.

    Right now you will get an error if you try to submit jobs requesting a W node in old Young because there aren't any.
    
    **In Young-ng:**

    Young-ng nodes down:

    - node-x12t-[001-006]     gpu
    - node-y12q-001          highmem
    - node-z12r-001           highmem

    6 GPU nodes, 1 Y and 1 Z node are down in Young-ng.

    Young-ng nodes up and staying in young-ng:

    - node-c12c-[001-036]
    - node-c12d-[001-032]
    - node-c12e-[001-036]
    - node-c12f-[001-032]
    - node-c12g-[001-036]
    - node-c12s-[002-031]
    - node-w12a-[001-016]     hbm

    That is 202 C nodes, 16 W nodes.

    Inside these ranges there are going to be a few individual nodes that are down for repair, but this is the main
    distribution right now.

  - 2026-09-18 09:55 - **Nodes up in SGE Young**

    The node transfer back into the SGE half of Young was completed and jobs began running on them at 19:20 last night.

    Sorry for the delay!

    These are the nodes in the SGE half that are up:

    - node-c12m-[001-036]
    - node-c12n-[001-032]
    - node-c12o-[001-032]
    - node-c12p-[001-032]
    - node-w12a-[017-032]     hbm

    We're just checking that the W nodes are correctly scheduling jobs. The C nodes are busy.

  - 2026-09-21 10:50 - **Update on status of GPU and high memory nodes**

    We were able to enable some more nodes on Friday after receiving information from the datacentre about what
    could safely be switched back on.

    In Young-ng, the GPU nodes have all been re-enabled, and we have set node-x12t-005 (which has 7 gpus only at
    the moment) to run the short interactive jobs, as it does not look like the failed gpu will be fixed soon and
    we can use the others in the meantime.

    The high memory nodes are also all up, node-y12q-001,node-z12r-001 in young-ng and node-y12q-[002-003],
    node-z12r-[002-003] in SGE Young.
    
  - 2026-09-22 11:00 - **Young will be running until the end of December; Gold allocations will continue**

    Young's original end of running time was the end of September this year. We have funds to continue running it
    until the end of December, so I have given the points of contact another full three-month allocation. The
    Gold allocation is still only available on SGE Young and not Young-ng.

  - 2026-10-20 11:50 - **Cooling problem in Young, some nodes off**

    There's another cooling issue affecting many of the racks in Young.

    For the time being, we have had to stop jobs running on these nodes:

    - CPU node-c12c/d/e/f (in Young-ng)
    - all of node-w (both halves of Young)
    - GPU node-x12t-[001-003] (in Young-ng)

    In `sinfo` on Young-ng these will show up as drain or drng (draining).

    I do not know yet when we might be able to switch these back on.

    Jobs are running on the remaining nodes.

  - 2026-10-20 14:45 - **Cooling problem in Young, some nodes off - fixed**

    Cooling has been restored and all the nodes above are allowed to run jobs again.

  - 2026-11-03 12:55 - **Planned outage for SGE Young on Tues 10 November; loss of external connectivity on 14 Nov**

    We are planning an outage for the old SGE half of Young on Tuesday 10 November for kernel updates and patching.

    We will drain the queue for 8am so jobs that cannot complete before then will stay in the queue until after the
    outage when they will start running again. You do not need to take any action.

    Login nodes login01 and login02 will each be down for around 15 minutes in turn to be rebooted. There will be a
    console message telling you this is happening if you logged in before the reboot.

    The compute nodes will take longer to update. We will re-enable jobs towards the end of the day when this is complete.

    This does not affect Young-ng.

    **Loss of external connectivity on Saturday 14 November**

    There is some more UCL network modernisation work happening on Saturday 14 November. Everything running internal to 
    Young and Young-ng should be able to continue, but anything that needs to connect out will be unable to do so for at 
    least part of the day, and you will be unable to log in during that time. This affects both the old and new halves of Young.

#### Latest on Young

  - 2026-11-04 13:35 - **Loss of external connectivity on 14 Nov postponed**

    The proposed UCL network modernisation outage of 14 November has now been postponed until next month, date to be confirmed.

    Our outage of SGE Young on Tues 10 November goes ahead.

  - 2026-11-04 14:25 - **Security updates being run on Kathleen, Myriad-ng, Young-ng today**

    We have some security updates and a minor Slurm update to roll out on the RHEL9 clusters (Kathleen, Myriad-ng,
    Young-ng). The security updates need applying as soon as possible, so we will be doing this today.

    The login nodes will be rebooted one at a time and there will be console messages explaining what is happening
    if you are logged in to that one, with plenty of notice.

    The compute nodes will have a rolling reboot, so after jobs finish on each one they will reboot and pick up the
    updated system image.

    There will not need to be an overall outage of the clusters.

    If anything does temporarily time out, it should be available again shortly.

  - 2026-11-10 11:45 - **Planned outage for SGE Young on Tues 10 November is complete**

    The planned outage for the SGE half of Young for kernel updates and patching is complete and jobs are running again.
    

### Michael

  - 2024-01-24 16:40 - Problem on Michael's admin nodes causing DNS failures - now solved

    We have been having DNS problems on Michael today since around 14:40, meaning that scheduler 
    commands were not working and running jobs may have errors, including failed username lookups. 
    New jobs trying to start during this time are likely to have failed on start up. Running jobs 
    may have been affected, so please check the outputs for any jobs that were running during 14:40 
    to 16:30 today.

    This was caused by a problem on the admin nodes that has now been sorted out.

  - 2024-09 Michael's new filesystem (shared with Young) is being readied for service.

#### Michael new filesystem

  - 2024-09-27 - Young and Michael outage for new filesystem on Mon 7 Oct - action required

    We will be replacing the two filesystems on Young and Michael with one new filesystem on
    **Monday 7 October 2024**.

    Both clusters will go into maintenance on Monday 7 Oct 2024 from 09:00am. Logins will not be
    possible until the maintenance is finished. Any jobs that won’t finish by the start of the
    maintenance window will stay queued. We aim to finish the maintenance within one day, so that
    you can access the clusters again on Tues 8 Oct.

    **Single login node outages between 2-4 Oct**

    From 2-4 October, Young `login02` and Michael `login11` will each be out of service for a day
    during this period for testing updates before the filesystem migration. There will be no
    interruption to jobs or logins to the general addresses `young.rc.ucl.ac.uk` and
    `michael.rc.ucl.ac.uk`. If you are on `login02` or `login11` at the time, you may see a message
    that it is about to go down for reboot, and if you have a tmux or screen session on that login
    node then it will be terminated. You will be able to log back in and be assigned to the other
    login node, Young `login01` or Michael `login10`.

    **Why the change:**

    * Young's filesystem is running on aging and error-prone hardware, and suffers from performance
      issues, especially for interactive work on the login nodes. The new Lustre should provide a
      vastly better experience.
    * Michael's filesystem is old and replacement parts are no longer available.
    * The new filesystem is a HPE ClusterStor Lustre filesystem and will enable both machines to keep
      running in a supported and maintainable manner.

    **After the maintenance, you have the following storage locations:**

    * `/home/username`: your new home directory on the new Lustre; backed up
    * `/scratch/username`: your new scratch directory on the new Lustre; not backed up
    * `/old_lustre/home/username`: your old home directory on the old Lustre; read-only
    * `/old_lustre/scratch/username`: your old scratch directory on the old Lustre; read-only

    If you currently have accounts on both Young and Michael, you will need to log into Young to
    see Young's `old_lustre` and into Michael to see Michael's `old_lustre`, but your home and
    Scratch will be the same on both, and the data you copy into it will be visible on both.

    **Quotas**

    On the new filesystem we are able to set separate home and Scratch quotas.

     * Home: 100G, backed up
     * Scratch: 250G by default

    Previously the default quota was 250G total.

    If you have an existing non-expired quota increase, we will increase your Scratch quota on
    the new filesystem to this amount. If you find you need an increased Scratch quota, you can
    run the `request_quota` command on either cluster and it will ask you for some information and
    send us a support ticket.

    **What you will need to do (after the maintenance):**

    * After login, you will notice that your new home and scratch directories are mostly empty.
      Please copy any data you need from your old home and scratch directories under `/old_lustre` to
      the appropriate new locations. Your existing SSH keys will all have been copied in so that you
      can log in. You can do this copy on the login nodes.
        - E.g. `cp -rp /old_lustre/home/username/data /home/username` will recursively copy with
          preserved permissions your old `data` directory and everything in it into your new home.
    * You have **three months and one week** to copy your data. After this, the `/old_lustre` will
      become unavailable.
    * Your queued jobs will be held (showing status `hqw` in qstat) and won’t start running
      automatically, as their job scripts will likely refer to locations on `/lustre` which won’t
      exist until you have copied over the data. After you have copied the data that your jobs
      need to the new Lustre, you can release the hold on your queued jobs.
        - E.g. `qrls $JOB_ID` will release a specific job ID, and `qrls all` will release all your jobs.
        - Released array jobs will have the first task in status `qw` and the rest in `hqw` - this is normal.
    * Depending on the amount of data, the copying may take some time, especially if you have many
      small files. If you wish to archive some of your data, consider creating tar archives straight
      away instead of copying data recursively.
        - E.g. `tar -czvf /home/username/Scratch/myarchive.tar.gz /old_lustre/home/username/data` will
          (c)reate a g(z)ipped archive (v)erbosely in the specified (f)ilename location. The contents
          will be everything in this user's old `data` directory.

    Further reminders will be sent before the `/old_lustre` locations are removed on **14 January 2025**.

    **Terms & Conditions update**

    We have updated our [Terms and Conditions for all services](https://www.rc.ucl.ac.uk/docs/Terms_and_Conditions/)
    - please take a look. It now defines our data retention policies and when we can access your data,
    among other things.


    These outages are listed on [Planned Outages](https://www.rc.ucl.ac.uk/docs/Planned_Outages/). 
    The information above will also be copied into the https://www.rc.ucl.ac.uk/docs/Status_page/ 
    sections for Young and Michael.

    Please email rc-support@ucl.ac.uk with any queries.

    If you are no longer using Young or Michael and wish to be removed from these mailing lists,
    email us confirming that we can delete your accounts and we will do so and remove you from the lists.

  - 2024-10-08 13:30 Logins are enabled.

    Logins are enabled again.

  - 2026-05-26 10:35 - **Outage on 27 June for electrical testing**

    The electrical testing that did not happen over Easter is now scheduled for 27 June and Michael will be
    fully down for that day, possibly the next day too. There will be no access and no jobs will be running. 

    The outage is listed at [Planned Outages](https://www.rc.ucl.ac.uk/docs/Planned_Outages/)

  - 2026-07-20 11:50 - **Plans for Michael operating system and scheduler upgrade**

    The below changes are not happening immediately, this is to let you know that they will be happening soon.

    We are upgrading the operating system on Michael to Red Hat Enterprise Linux 9 (from 7) and changing the
    scheduler to Slurm rather than SGE.

    We will do this in stages, so first we will move half the nodes into `michael-ng.rc.ucl.ac.uk` (the new part)
    and leaving the other half running the existing environment. (The address `michael-ng.rc.ucl.ac.uk` is not
    active yet and is what we are waiting for - we will send you another email when it is ready).

    **Jobscripts**

    Once you have access to Michael-ng your jobscripts will need to be rewritten as Slurm jobscripts, and there
    are different commands for submitting jobs and checking your job status. Please see the following
    documentation pages for specifics on using Slurm.

    - [Usage of Slurm](https://www.rc.ucl.ac.uk/docs/Supplementary/Slurm/)
    - [Slurm Example Jobscripts](https://www.rc.ucl.ac.uk/docs/Supplementary/Slurm_Example_Jobscripts/)

    **Plan for remainder of upgrade**

    Please give us feedback on what is or isn't working in the new environment and if any software you rely on is missing.

    Assuming no large changes are needed, we then plan to move all of Michael's nodes into michael-ng one month later.

    **Free use**

    There is not currently a priority allocation mechanism available on Michael-ng, but we do not have anyone
    managing the Faraday Institution's Gold allocations right now either, so in both cases only free jobs are
    available and the scheduler's per user fair share controls what runs.

    **Michael lifetime and retirement dates**

    The old type-K nodes will be available for running jobs until the end of September 2026, after which they will
    be retired.

    The type-A nodes will be available until the end of March 2027, after which Michael will cease running as a service.
    There will be another two months of login access for data retrieval after it stops running jobs, and then Michael
    as a whole will be retired. 

  - 2026-08-20 17:50 - **Partial Michael Outage and At-Risk Period Due to Water Leak**

    There is a water leak in the data centre Michael occupies, so we're preventing new jobs starting on the nearby nodes
    in preparation for repair work that should happen early this week.

    In addition, it's possible that the leak could be more extensive than we know so far, or that the repair works could
    involve more extensive work than expected, so please be aware that we may have to take the rest of the cluster offline
    at short notice next week.

    Hopefully we'll be able to tell you more by the end of the day on Monday.

    Please accept our apologies for any hassle caused.

  - 2026-08-25 16:20 - **Partial Michael Outage and At-Risk Period Due to Water Leak Ongoing**

    There are continuing leaks in that area of the datacentre and so the affected and nearby nodes (208 A-type nodes)
    are not being re-enabled.

    The rest of Michael continues to run jobs. We have not been informed of the need for a full cluster outage at present
    but investigation is ongoing.

    Apologies!

  - 2026-08-27 15:40 - **Michael leak fixed**

    The leak has been fixed and jobs can start again on all the A-type nodes in Michael.

  - 2026-09-10 12:30 - **Network Modernisation outage for Young, Michael, Kathleen on 15 Sept**

    The Network Modernisation outage to replace central UCL switches that was previously postponed has been rescheduled for
    **Tuesday 15 September**.

    The outage is expected to be completed within that day, but if it takes longer it may extend into Wednesday 16 September.

    We will be draining jobs on the clusters so that they will only start if they can complete before the outage, or else they will
    wait in the queue until it is over and they can be scheduled again. You do not need to take any action.

    There will be no access to the clusters when the switches are being swapped out. Young and Kathleen should have short outages
    as only one switch needs swapping, while Michael will take longer.

  - 2026-09-17 11:40 - **Jobs running again on Michael**

    Jobs are running again on Michael.

    Sorry for the delay, it did take a long time on Michael for the switch changes on Tuesday, and then we had further
    resilience work that needed doing that was pushed to Wednesday.

  - 2026-09-29 13:55 - **Oldest nodes in Michael being retired; RHEL9 and Slurm are coming**

    The type-K nodes in Michael are due to be retired. 

    Here's what we sent in July, available at https://www.rc.ucl.ac.uk/docs/Status_page/#michael:

    "Michael lifetime and retirement dates
    
    The old type-K nodes will be available for running jobs until the end of September 2026, after which they will be retired.
    
    The type-A nodes will be available until the end of March 2027, after which Michael will cease running as a service.
    There will be another two months of login access for data retrieval after it stops running jobs, and then Michael as
    a whole will be retired."

    Since we didn't give a week's notice and the Network Modernisation outage was going on, we are running the K nodes
    for another week and are draining them for **Tuesday 6 October**, after which they will not run any more jobs. The type-A
    nodes will keep running jobs.

    **OS and scheduler upgrade**

    We are also going to proceed with the move of the type-A nodes into an upgraded part of the cluster ("Michael-ng"),
    running RHEL 9 as the operating system and Slurm as the scheduler.

    We will be finalising the scheduler configuration, putting half the type-A compute nodes into it and giving you access to
    it. Hopefully during the week of 19 October, but it may depend on other system outages we need to arrange for other clusters,
    so we will confirm that nearer the time. A month after that if no issues are reported, we will move all the type-A nodes
    into Michael-ng and Michael will be fully upgraded.

  - 2026-09-29 16:30 - **Outage of A nodes for security updates**

    We also need to have an outage of the A-type nodes on Tuesday 6 October to apply security updates. We expect this to
    take approximately 3 hours.

    Jobs will begin running on the A nodes again later on Tuesday.

  - 2026-10-06 14:50 - **Outage over, K nodes retired**

    Michael's A-type nodes have had jobs re-enabled now.

    The K-type nodes have been removed from the scheduler and will no longer show up. If you have any jobs in the queue
    requesting K-type nodes only, they will not be able to run.

  - 2026-11-03 14:30 - **Loss of external connectivity on 14 Nov on Michael**

    There is some more UCL network modernisation work happening on Saturday 14 November. Everything running internal
    to Michael should be able to continue, but anything that needs to connect out will be unable to do so for at least
    part of the day, and you will be unable to log in during that time. 

  - 2026-11-04 13:35 - **Loss of external connectivity on 14 Nov postponed**

    The proposed UCL network modernisation outage of 14 November has now been postponed until next month, date to be confirmed.

  - 2026-11-11 13:10 - **RHEL9 section of Michael to be available on Tues 24 Nov**

    We are finally able to start moving Michael nodes into its RHEL9 and Slurm segment. We will be referring to this
    part of the cluster as "Michael-ng".

    Half the compute nodes will be drained for the morning of Tuesday 24 November and will be added to Michael-ng. We
    expect you to be able to log in to it by the end of the day, though it may be Wednesday morning, we will keep you updated.

    Once Michael-ng is ready to be logged into, you will access it via `michael-ng.rc.ucl.ac.uk`. You will still be able
    to access the SGE half of Michael at `michael.rc.ucl.ac.uk`.

    Everyone who has run a job on Michael in 2026 will be able to log into Michael-ng. If anyone needs access who hasn't
    run a job in 2026, please email rc-support@ucl.ac.uk and we'll get you added. The filesystem is the same so your existing
    SSH key will continue to work on both halves.

    **Software stack**

    The new software stack is primarily managed by Spack. There is a new top-level module called `ucl-stack/2026-04` that makes
    this version of the stack available to you. The intent is that we'll have more regular updates of the whole stack over time,
    and the current and previous one will be available and older ones are deprecated then deleted.
    
    There is a new `default-modules/2026-04` that loads some modules by default for you.
    
    The default compiler is now GCC and the default MPI is OpenMPI. There is also an Intel OneAPI compiler and mpi.
    
    Type `module avail` to see the software. We have kept a lot of dependencies for software as hidden modules that don't
    show up in the list by default, but you can see them with `module avail --all` or by searching for something specific, like
    `module avail libpng`. You will see that there is a hash value at the end of the module name for these hidden modules.
    
    To make the modules available on both the old and new halves of Michael, a long time ago we made changes to your .bashrc,
    a file in your home directory that sets some things up every time you log in. If you have changed your .bashrc since we did
    this, you can find the new default one at `/etc/skel/.bashrc`.
    
    If you had installed software in your home directory, this is unlikely to work on michael-ng as all the system libraries have
    changed. It will probably need a new install for michael-ng. (You have the same home directory with the same contents on both
    halves of Michael).

    **Why are there -avx2 modules?**

    If you do module avail vasp for example you will see two sets of modules:

```
--------------------------------------------- /apps/spack/0.23/deploy/2026-04/modules/linux-rhel9-x86_64_v3 ----------------------------------------------
vasp/5.4.4-intel-oneapi-mpi/oneapi-2024.2.1-avx2  vasp/6.5.1-intel-oneapi-mpi/oneapi-2024.2.1-avx2
vasp/6.4.3-intel-oneapi-mpi/oneapi-2024.2.1-avx2  vasp/6.6.1-intel-oneapi-mpi/oneapi-2024.2.1-avx2

--------------------------------------------- /apps/spack/0.23/deploy/2026-04/modules/linux-rhel9-x86_64_v4 ----------------------------------------------
vasp/5.4.4-intel-oneapi-mpi/oneapi-2024.2.1  vasp/6.5.1-intel-oneapi-mpi/oneapi-2024.2.1
vasp/6.4.3-intel-oneapi-mpi/oneapi-2024.2.1  vasp/6.6.1-intel-oneapi-mpi/oneapi-2024.2.1
```

  - This is because this software stack was created for use on both Michael and Young, at the time type-K nodes were
    still in place, and Young has GPU nodes without AVX512. The next iteration will be simplified. (Michael and Young
    share a filesystem these days, so there is only one application install location).

    Where both exist, you should use the modules in the linux-rhel9-x86_64_v4 section that do not have -avx2 in the name,
    in order for avx512 instructions to be available.

    **Jobscripts**

    Once you have access to Michael-ng your jobscripts will need to be rewritten as Slurm jobscripts, and there are
    different commands for submitting jobs and checking your job status. Please see the following documentation pages
    for specifics on using Slurm.

    - [Usage of Slurm](https://www.rc.ucl.ac.uk/docs/Supplementary/Slurm/)
    - [Slurm Example Jobscripts](https://www.rc.ucl.ac.uk/docs/Supplementary/Slurm_Example_Jobscripts/)
   
    **Projects**

    We have created the existing Faraday projects in Slurm as accounts. The names will be entirely lower case, eg
    `faraday_catmat` and `faraday_msm_dos` instead of `Faraday_CATMAT` and `Faraday_MSM_dos`.

    Instead of specifying the account like this:

```
    #$ -P Free
    #$ -A Faraday_CATMAT
```

  - You would do

```
    #SBATCH --account=faraday_catmat
```

  - You have been added to the accounts you have submitted jobs under in the last year - again contact us if you want
    to submit jobs under other accounts.

    There will be an updated `budgets` command on Michael-ng that you can run to see the accounts you are in.

    **Plan for remainder of upgrade**

    Please give us feedback on what is or isn't working in the new environment and if any software you rely on is missing.
    
    Assuming no large changes are needed, we then plan to move all of Michael's nodes into michael-ng before UCL Christmas
    closing on afternoon of 23 Dec (ideally we will complete the move the week of 14 December).

  - 2026-11-25 13:00 - **RHEL9 section of Michael is available**

    You should be able to log in to `michael-ng.rc.ucl.ac.uk` or to a specific login node with `login21.michael-ng.rc.ucl.ac.uk`
    or `login22.michael-ng.rc.ucl.ac.uk`.

    Everyone who has run a job on Michael in 2026 will be able to log into Michael-ng. If anyone needs access who hasn't
    run a job in 2026, please email rc-support@ucl.ac.uk and we'll get you added. The filesystem is the same so your existing
    SSH key will continue to work on both halves.

    **Software stack**

    The new software stack is primarily managed by Spack. There is a new top-level module called `ucl-stack/2026-04` that makes
    this version of the stack available to you. The intent is that we'll have more regular updates of the whole stack over time,
    and the current and previous one will be available and older ones are deprecated then deleted.
    
    There is a new `default-modules/2026-04` that loads some modules by default for you.
    
    The default compiler is now GCC and the default MPI is OpenMPI. There is also an Intel OneAPI compiler and mpi.
    
    Type `module avail` to see the software. We have kept a lot of dependencies for software as hidden modules that don't
    show up in the list by default, but you can see them with `module avail --all` or by searching for something specific, like
    `module avail libpng`. You will see that there is a hash value at the end of the module name for these hidden modules.
    
    To make the modules available on both the old and new halves of Michael, a long time ago we made changes to your .bashrc,
    a file in your home directory that sets some things up every time you log in. If you have changed your .bashrc since we did
    this, you can find the new default one at `/etc/skel/.bashrc`.
    
    If you had installed software in your home directory, this is unlikely to work on michael-ng as all the system libraries have
    changed. It will probably need a new install for michael-ng. (You have the same home directory with the same contents on both
    halves of Michael).

    **Why are there -avx2 modules?**

    If you do module avail vasp for example you will see two sets of modules:

```
--------------------------------------------- /apps/spack/0.23/deploy/2026-04/modules/linux-rhel9-x86_64_v3 ----------------------------------------------
vasp/5.4.4-intel-oneapi-mpi/oneapi-2024.2.1-avx2  vasp/6.5.1-intel-oneapi-mpi/oneapi-2024.2.1-avx2
vasp/6.4.3-intel-oneapi-mpi/oneapi-2024.2.1-avx2  vasp/6.6.1-intel-oneapi-mpi/oneapi-2024.2.1-avx2

--------------------------------------------- /apps/spack/0.23/deploy/2026-04/modules/linux-rhel9-x86_64_v4 ----------------------------------------------
vasp/5.4.4-intel-oneapi-mpi/oneapi-2024.2.1  vasp/6.5.1-intel-oneapi-mpi/oneapi-2024.2.1
vasp/6.4.3-intel-oneapi-mpi/oneapi-2024.2.1  vasp/6.6.1-intel-oneapi-mpi/oneapi-2024.2.1
```

  - This is because this software stack was created for use on both Michael and Young, at the time type-K nodes were
    still in place, and Young has GPU nodes without AVX512. The next iteration will be simplified. (Michael and Young
    share a filesystem these days, so there is only one application install location).

    Where both exist, you should use the modules in the linux-rhel9-x86_64_v4 section that do not have -avx2 in the name,
    in order for avx512 instructions to be available.

    **Jobscripts**

    Once you have access to Michael-ng your jobscripts will need to be rewritten as Slurm jobscripts, and there are
    different commands for submitting jobs and checking your job status. Please see the following documentation pages
    for specifics on using Slurm.

    - [Usage of Slurm](https://www.rc.ucl.ac.uk/docs/Supplementary/Slurm/)
    - [Slurm Example Jobscripts](https://www.rc.ucl.ac.uk/docs/Supplementary/Slurm_Example_Jobscripts/)
   
    **Projects**

    We have created the existing Faraday projects in Slurm as accounts. The names will be entirely lower case, eg
    `faraday_catmat` and `faraday_msm_dos` instead of `Faraday_CATMAT` and `Faraday_MSM_dos`.

    Instead of specifying the account like this:

```
    #$ -P Free
    #$ -A Faraday_CATMAT
```

  - You would do

```
    #SBATCH --account=faraday_catmat
```

  - You have been added to the accounts you have submitted jobs under in the last year - again contact us if you want
    to submit jobs under other accounts.

    The `budgets` command on Michael-ng will show you the accounts you are in.

    **Plan for remainder of upgrade**

    Please give us feedback on what is or isn't working in the new environment and if any software you rely on is missing.
    
    Assuming no large changes are needed, we then plan to move all of Michael's nodes into michael-ng before UCL Christmas
    closing on afternoon of 23 Dec (ideally we will complete the move the week of 14 December).    

#### Latest on Michael

  - 2026-12-09 13:40 - **Rest of Michael being migrated to Michael-ng on Tues 15 Dec**

    We are planning to migrate the second half of Michael's compute out of SGE and into Michael-ng and the Slurm environment on
    Tuesday 15 December.

    We will be draining jobs in the old half of Michael for 8am on Tuesday 15 December, so if they do not have time to complete
    before then, they will never be able to start.

    We will be adding those nodes to Michael-ng. Reimaging them can take some time, so they won't be available immediately the
    same day for running jobs, but will become so as they finish being upgraded. There may be a brief Slurm outage as we update
    the configuration.

    The old login nodes will be removed a few days after, so only the upgraded login nodes will be available. Eventually we will
    redirect the `michael.rc.ucl.ac.uk` address and `login01` and `login02` addresses to the same place as `michael-ng-rc.ucl.ac.uk`
    and `login21` and `login22` but there will be a transition period where you cannot use the `michael.rc.ucl.ac.uk` address to
    access the cluster and need to use `michael-ng.rc.ucl.ac.uk` only.

    If you have not looked at Michael-ng yet and are still using Michael, there is information at [Michael new operating system and scheduler](https://www.rc.ucl.ac.uk/docs/Clusters/Michael/#new-operating-system-and-scheduler)

    **UCL Christmas Closing**

    UCL will be closed from the afternoon of 23 December and we will be back on 4 January. There will be no response to tickets
    during this time and if anything breaks we will fix it when we are back.

    **Loss of external connectivity on 9 Jan**

    The UCL network modernisation work has been rescheduled to Saturday 9 January 2027. Everything running internal to Michael
    should be able to continue, but anything that needs to connect out will be unable to do so for at least part of the day, and
    you will be unable to log in during that time.

    These will be added to the [Status page](https://www.rc.ucl.ac.uk/docs/Status_page/#latest-on-michael) and [Planned Outages](https://www.rc.ucl.ac.uk/docs/Planned_Outages/).

  - 2026-12-15 16:15 - **Migration to Michael-ng complete**

    The migration of all nodes to Michael-ng was complete around 14:20 today. The old login nodes and `michael.rc.ucl.ac.uk`
    address will be unavailable in a few days and at some point after Christmas will be redirected to the new login nodes.
    Please use the `michael-ng.rc.ucl.ac.uk` address in the meantime.

    Our user documentation was temporarily inaccessible from outside UCL earlier this week but is back. (If at any point our
    user documentation is not loading, you can also find it at https://github-pages.arc.ucl.ac.uk/mkdocs-rc-docs/ - bookmark
    in advance!)


### Thomas

  - Thomas is now retired.

