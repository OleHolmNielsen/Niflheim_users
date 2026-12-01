.. _Niflheim_Getting_Started:

========================
Niflheim Getting Started
========================

Click on a heading to expand or collapse it, or use the menu bar on the left.

Overview of the Niflheim cluster
================================

* Compute nodes are described in the :ref:`Hardware` page.
* RockyLinux_ 9 operating system (Linux_ OS). 
* Slurm_ batch queueing system.
* `Software Modules`_ using Lmod_ and `EasyBuild modules`_.
* Usage `accounting reports`_ (access restricted to the DTU network).
* User support: Please see the :ref:`Niflheim_support` page.

.. _EasyBuild modules: https://wiki.fysik.dtu.dk/Niflheim_system/EasyBuild_modules/
.. _accounting reports: https://wiki.fysik.dtu.dk/graphs/accounting_reports.html

.. _Login_nodes:

Login to Niflheim
=================

See the :ref:`Access_to_Niflheim` section about getting access.
Login to *Niflheim* is available using SSH_ **only** from within the DTU network.
If you are outside of DTU, please log in to the `DTU VPN`_ service or the G-databar_ first.

.. _G-databar: https://www.gbar.dtu.dk/

It is recommended to login to the node type identical to the compute nodes onto which you submit batch jobs,
see :ref:`compute_node_partitions` and the :ref:`Hardware` page.
This rule will ensure that if you build your own compiled code,
it is going to run only on compatible compute node hardware,
see :ref:`binary_compiled_code`.

Niflheim's login nodes
----------------------

All login nodes run RockyLinux_ 9, have 2 threads (Hyperthreading_) per CPU core, and have the full hostname ``<name>.fysik.dtu.dk``:

.. list-table::
  :header-rows: 1
  :widths: 2 3 5 2 3

  * - Login nodes
    - Partitions
    - CPU
    - RAM
    - CPU_ARCH
  * - | sylg
      | slid2
      | slid
    - xeon24el9
    - | Intel Xeon E5-2650 v4 @ 2.20GHz
      | 24 cores / 48 threads (2 sockets)
      | Broadwell_
    - 256 GB
    - broadwell_el9
  * - | svol
      | thul
    - | xeon40el9
      | sm3090el9
    - | Intel Xeon Gold 6148
      | 40 cores / 80 threads (2 sockets)
      | Skylake_, AVX512_
    - 384 GB
    - skylake_el9
  * - vid
    - | xeon40el9
      | sm3090el9
    - | Intel Xeon Gold 6138
      | 40 cores / 80 threads (2 sockets)
      | Skylake_, AVX512_
    - 384 GB
    - skylake_el9
  * - surt
    - | xeon56el9
      | a100el9
    - | Intel Xeon Gold 6348 @ 2.60GHz
      | 56 cores / 112 threads (2 sockets)
      | `Ice Lake`_, AVX512_
    - 512 GB
    - icelake_el9
  * - hrid
    - | xeon56el9
      | a100el9
    - | Intel Xeon Silver 4310 @ 2.10GHz
      | 12 cores / 24 threads (1 socket)
      | `Ice Lake`_, AVX512_
    - 128 GB
    - icelake_el9
  * - sara
    - | xeon32el9
      | h200el9
    - | Intel Xeon Gold 6430 @ 2.10GHz
      | 32 cores / 64 threads (1 socket)
      | `Sapphire Rapids`_, AVX512_
    - 512 GB
    - sapphirerapids_el9
  * - fjorm
    - epyc96el9
    - | AMD EPYC_ 9124
      | 16 cores / 32 threads (1 socket)
      | Genoa_, Zen4_
    - 384 GB
    - epyc9004_el9

* On ``surt``, ``hrid`` and ``sara``: Please build all applications with the latest Intel MKL_ math library (see `Software environment modules`_ below)!
* On ``fjorm``: Please build all applications for ``epyc96el9`` with the latest ``foss`` toolchain (see `Software environment modules`_ below)!
  Note that the ``epyc96el9`` compute nodes have 96 CPU cores, whereas ``fjorm`` has only 16.

.. _AVX512: https://en.wikipedia.org/wiki/AVX-512
.. _MKL: https://en.wikipedia.org/wiki/Math_Kernel_Library
.. _AVX: https://en.wikipedia.org/wiki/Advanced_Vector_Extensions
.. _AVX2: https://en.wikipedia.org/wiki/Advanced_Vector_Extensions#Advanced_Vector_Extensions_2
.. _Sapphire Rapids: https://en.wikipedia.org/wiki/Sapphire_Rapids
.. _EPYC: https://en.wikipedia.org/wiki/Epyc
.. _Genoa: https://en.wikichip.org/wiki/amd/cores/genoa

Notes on the usage of login nodes
---------------------------------

* The login nodes are shared by many users, and no single user should monopolize any login nodes and disturb the other users.

* **Long tasks must always be submitted as batch jobs**.

* The standard limit for the total CPU time a user's processes can accumulate is **20 minutes**
  before the process will be terminated automatically.

* The login nodes ``slid2`` and ``slid`` would be acceptable for longer-running tasks (such as file transfers etc.),
  and currently no CPU time limit has been set on these nodes.

SSH setup
---------

The SSH_ (*Secure Shell*) communication protocol is described widely on the Internet.
The user's SSH_ configuration files and `cryptographic keys <https://www.ssh.com/academy/ssh/public-key-authentication>`_
are stored in the directory ``$HOME/.ssh/`` on Linux_ systems.

You are encouraged to configure SSH_ keys on your own PC so that you can login to Niflheim without entering a password:

* Linux_ users: See for example 
  `Creating an SSH Key Pair and Configuring Public Key Authentication on a Server <https://www.linode.com/docs/guides/use-public-key-authentication-with-ssh/>`_.

* macOS_ users: See for example `Manually generating your SSH key in macOS
  <https://docs.joyent.com/public-cloud/getting-started/ssh-keys/generating-an-ssh-key-manually/manually-generating-your-ssh-key-in-mac-os-x>`_.

* Windows users can use the free PuTTY_ SSH_ client and read the instructions
  `Using public keys for SSH authentication <https://the.earth.li/~sgtatham/putty/0.76/htmldoc/Chapter8.html#pubkey>`_.
  The Windows PC should run PuTTY_ 's application `Pageant <https://the.earth.li/~sgtatham/putty/0.76/htmldoc/Chapter9.html#pageant>`_ 
  for authentication.

* Windows users may alternatively install the graphical MobaXterm_ X server and SSH client.
  **Warning**: MobaXterm_ has a *Remote Monitoring* feature that probes the login node every second so that it can display a remote status bar at the bottom of the terminal window.
  It is not on by default, and we request that you **do not use** it because it overloads the login nodes!

The SSH **public key** from your PC can be appended to the file ``$HOME/.ssh/authorized_keys`` to enable password-less logins.

.. warning::
   DO NOT copy SSH keys from Niflheim to any external computer (for example, your PC) for reasons of security!
   The Niflheim SSH keys must only be used on the Niflheim system.

   You have to generate your own SSH keys on your own PC using your preferred SSH software.
   For example, on Windows the PuTTY_ tool has a PuTTYgen tool.

**Optional**: You may create SSH keys using this command on any Niflheim login node::

  authorized_keys

The SSH_ key files will be created in the directory ``$HOME/.ssh/``.
This can be necessary if you use commercial MPI libraries which use SSH instead of the recommended Slurm_ method for starting tasks.

.. _PuTTY: https://www.chiark.greenend.org.uk/~sgtatham/putty/

Home directory, disk quota and other file servers
=================================================

Every user has a personal home directory on one of the Niflheim file servers,
located in a file system allocated to the research group (for example, ``/home/energy/``).
Read more about the concept of a `Home directory`_.

The home directory file servers have a **daily backup** of all changed files.
To request a manual restore of lost files, please send mail to the address in the :ref:`Niflheim_support` page.

It is very important that every user **refrain from overloading the home folder file servers**!
This may happen when jobs write temporary files to their ``$HOME`` directories on those file servers. See :ref:`compute_node_tmp` for how to avoid this.


Access to directories of other users
------------------------------------

According to DTU's IT security policies, user home directories are personal and private,
and you are **not permitted** to access in any way the directories of other users,
even if file permissions would make this technically possible.

In the page :ref:`file-security-on-niflheim` we give detailed instructions for protecting your files.
Please contact the :ref:`Niflheim_support` if you would like further advice.

.. _Home directory: https://en.wikipedia.org/wiki/Home_directory

Disk quotas
-----------

A `Disk quota`_ limits the amount of storage space which you can use.
If you should exceed one of your `Disk quota`_ values, the system will send E-mail warnings to you.
Please clean up files that are no longer needed,
but if your projects require a higher `Disk quota`_ you should contact the :ref:`Niflheim_support`.

You can view your current `Disk quota`_ with this command::

  quota -s

To view file systems mounted on the node (omitting temporary file systems)::

  df -Phx tmpfs

.. _Disk quota: https://en.wikipedia.org/wiki/Disk_quota

Scratch file servers
--------------------

Apart from home folders it is also possible to get a folder on a scratch server, e.g. ``/home/scratch12/<USER>``. The scratch folders are similar to the home folder **except** there is no backup. See more info and examples for how to utilize scratch folder at :doc:`Niflheim_scratch_servers`.

**Do not** use ``/scratch/<USER>`` on the login nodes as long term storage. Data in those folders can be removed without warning.

.. toctree::
   :hidden:
   :maxdepth: 1

   Niflheim_scratch_servers

.. _binary_compiled_code:

Usage of binary compiled code
=============================

Users of Niflheim should be aware of some important facts about **different CPU types**.
More recent CPUs implement new machine instructions (for example, AVX_ or AVX2_ vector instructions) which do not exist on older generations of CPUs.
The general rules of CPU usage are:

* Code compiled on **newer** CPUs may likely crash if executed on **older** CPUs.
* Code compiled on **older** CPUs (older node types) is likely to **run much slower on newer nodes**
  because performance-enhancing vector instructions etc. are not used.
* **Do not run old binaries** compiled on other and older systems (such as CentOS_ 7 Linux).
  Such binaries will run slowly or may likely crash.

Read more about CPU architectures and instructions here:

* `Instruction set architecture <https://en.wikipedia.org/wiki/Instruction_set_architecture>`_.
* `x86_64 instruction set <https://en.wikipedia.org/wiki/X86-64>`_.

.. _CentOS: https://www.centos.org/

File transfer to and from Niflheim
==================================

If you need to transfer files to and from Niflheim, please use SSH's transfer method `scp <https://en.wikipedia.org/wiki/Secure_copy>`_ (*Secure Copy*).

You can also synchronize directories between Niflheim and your local (CAMD)
machine in a simple way by using `rsync <https://rsync.samba.org/>`_ over an SSH connection.
On your local machine you may find these commands useful::

  From Niflheim to your local machine:
  rsync -av -e ssh sylg.fysik.dtu.dk:niflheim_directory/ local_directory/

  From your local machine to Niflheim:
  rsync -av -e ssh local_directory/ sylg.fysik.dtu.dk:niflheim_directory/

(Note that the **trailing slash** ``/`` is important with ``rsync`` - read the ``rsync`` man-page first).

Another useful option to ``rsync`` is ``--exclude-from=FILE`` that allows one to exclude files/directories specified in the file ``FILE``.
Note that paths in ``FILE`` must be relative to the root directory of the source, e.g. ``niflheim_directory/`` in the first example above.

If the disk on your local machine is formatted as a Windows FAT_/FAT32 filesystem (for example, on an external USB disk) 
we suggest using these flags with *rsync*::

  rsync -rltv --modify-window=1 -e ssh sylg.fysik.dtu.dk:niflheim_directory/ USB-disk/

If the disk on your local machine is formatted as a Windows ExFAT_ filesystem (for example, on an external USB disk) use `these options <https://www.scivision.dev/rsync-to-exfat-drive/>`_::

  rsync -rltv -e ssh sylg.fysik.dtu.dk:niflheim_directory/ USB-disk/

.. note::
   About ExFAT_ file systems:

   * ExFAT_ file systems do not support the concept of a `symbolic link`_ (soft link) file.
   * File names **must not** contain ":" or other special characters, see `www.ntfs.com <https://www.ntfs.com/exfat-filename-dentry.htm>`_.
     Such file names may be renamed using the Linux_ rename_ command.

Windows users may use `WinSCP <https://winscp.net/eng/docs/introduction>`_ or `FileZilla <https://filezilla-project.org/>`_, to do ``scp`` or ``sftp`` operations.

.. _FAT: https://en.wikipedia.org/wiki/File_Allocation_Table
.. _ExFAT: https://en.wikipedia.org/wiki/ExFAT
.. _symbolic link: https://superuser.com/questions/1256530/linux-links-shortcuts-in-exfat-filesystem
.. _rename: https://man7.org/linux/man-pages/man1/rename.1.html

Slurm batch queueing system
===========================

Here is a brief introduction to the usage of Slurm_:

* `Slurm tutorials`_ from the creators of the software.
* `Slurm Quick Start`_ User Guide.
* `Slurm documentation`_.
* `Command Summary`_ (2-page sheet).
* `Slurm FAQ`_.
* `Slurm Quick Start Tutorial <https://www.ceci-hpc.be/slurm_tutorial.html>`_ from CÉCI in Belgium.
* `Transitioning to SLURM from Moab/Torque <https://sites.google.com/a/case.edu/hpc-upgraded-cluster/slurm-cluster-commands>`_.

.. _Slurm tutorials: https://slurm.schedmd.com/tutorials.html
.. _Slurm Quick Start: https://slurm.schedmd.com/quickstart.html
.. _Slurm documentation: https://slurm.schedmd.com/
.. _Slurm FAQ: https://slurm.schedmd.com/faq.html
.. _Command Summary: https://slurm.schedmd.com/pdfs/summary.pdf

.. _compute_node_partitions:

Compute node partitions
-----------------------

Slurm_ node **partitions** are the compute resources in Slurm_ which group nodes into logical (and possibly overlapping) sets.

To display the status of all available Slurm_ partitions use the ``showpartitions`` command (append ``-h`` for help).

Niflheim contains a number of node partitions with different types of CPU architecture hardware and the corresponding recommended :ref:`login nodes <Login_nodes>`:

.. list-table::
  :header-rows: 1
  :widths: 2 1 3 2 2 2

  * - Partition
    - | Login
      | nodes
    - | CPU+GPU
      | architectures
    - | CPU
      | cores
    - RAM
    - | /tmp
      | disk
  * - | xeon24el9
      | xeon24el9_test
      | xeon24el9_week
    - | slid
      | slid2
      | sylg
    - Broadwell_
    - 24
    - 254 GB
    - 140 GB
  * - xeon24el9_512
    - slid
    - Broadwell_
    - 24
    - 512 GB
    - 140 GB
  * - xeon40el9
    - | vid
      | svol
      | thul
    - | Skylake_
      | `Cascade Lake`_
    - 40
    - 380 GB
    - 140 GB
  * - xeon40el9_768
    - | vid
      | svol
      | thul
    - Skylake_
    - 40
    - 760 GB
    - 140 GB
  * - xeon56el9
    - | surt
      | hrid
    - `Ice Lake`_
    - 56
    - 512 GB
    - 293 GB
  * - | xeon32el9
      | xeon32el9_week
    - sara
    - `Sapphire Rapids`_
    - 32 
    - 4096 GB
    - 14 TB
  * - epyc96el9
    - fjorm
    - | EPYC_ Zen4_ 
      | 9474F_
    - 96
    - 768 GB
    - 1.7 TB
  * - | sm3090el9
      | sm3090el9_devel
      | sm3090el9_768
    - | vid
      | svol
      | thul
    - | `Cascade Lake`_ +
      | RTX3090_ GPUs 
      | (24 GB)
    - | 80 
      | (40+ HT_)
    - | 191 GB
      | 768 GB (_768)
    - 800 GB
  * - | a100el9
      | a100el9_week
    - | surt
      | hrid
    - | `Ice Lake`_ +
      | 4* A100_ GPUs 
      | (80 GB)
      | with NVLink_
    - | 128 
      | (64+ HT_) 
    - 512 GB
    - 1.7 TB
  * - h200el9
    - sara
    - | `Sapphire Rapids`_ +
      | 4* H200_ GPUs 
      | (141 GB)
      | with NVLink_
    - | 96 
      | (48+ HT_) 
    - 512 GB
    - 800 GB

**Please notice** the following points:

* All :ref:`login nodes <Login_nodes>` and compute nodes are running the RockyLinux_ 9 (**EL9**) OS.

* The default **maximum time limit** for jobs is **50 hours** in all partitions.
  Some partitions will accept jobs up to **1 week** (168 hours), please use the ``showpartitions`` command to view all available partitions.
  The ``xeon24el9_test`` partition has a 10 minute time limit and must be used only for development tests.

* Please use **all CPU cores** in the most modern CPU compute nodes (``xeon40el9``, ``xeon56el9``, and ``epyc96el9`` partitions),
  and do not submit jobs to these partitions which only use partial nodes.

* For partial-node jobs (1 to 24 CPU cores on a single node), including single-core jobs, please submit to the ``xeon24el9`` partition.

* Partial node jobs are also permitted in the partition ``xeon32el9`` (**BIG memory**) as well as the GPU partitions ``sm3090el9``, ``a100el9``, and ``h200el9``.

* Please do not use the GPU partitions ``a100el9``, ``h200el9``, or ``sm3090el9`` unless your group has been authorized to use GPUs.

* The RAM memory is slightly less than the physical RAM due to operating system overheads.

* The ``xeon40el9`` partition consists of both Skylake_ and `Cascade Lake`_ CPU types.
  While these CPUs are (almost) binary compatible, the new `Cascade Lake`_ CPUs will have a higher performance.

* Some partitions are overlapping so that nodes with more memory are also members of the partition with the lower amount of memory.

* The **local node scratch disk space** is **shared** between all Slurm_ jobs currently running on the node, see :ref:`compute_node_tmp`.

.. _HT: https://en.wikipedia.org/wiki/Hyper-threading

Compute nodes and jobs
----------------------

Use sinfo_ to view available nodes::

  sinfo

and to view the queue use squeue_::

  squeue

and for an individual user ($USER in this example)::

  squeue -u $USER

To see detailed information about a job-id use this command::

  showjob <jobid>

List of pending jobs in the same order considered for scheduling by Slurm::

  squeue --priority --sort=-p,i --states=PD

Hint: Set an environment variable in your ``.bashrc`` file so that the default output format contains more information::

  export SQUEUE_FORMAT="%.18i %.9P %.8j %.8u %.10T %.9Q %.10M %.9l %.6D %.6C %R"

or for even more details::

  export SQUEUE_FORMAT2="JobID:8,Partition:11,QOS:7,Name:10 ,UserName:9,Account:9,State:8,PriorityLong:9,ReasonList: ,TimeUsed:12,SubmitTime,TimeLimit:11,NumNodes:6,NumCPUs:5,MinMemory:6"

To change the time display format see ``man squeue``, for example::

  export SLURM_TIME_FORMAT="%a %T"

To show all jobs on the system with one line per user::

  showuserjobs

Submitting batch jobs to Niflheim
---------------------------------

The command sbatch_ is used to submit jobs to the batch queue.
Submit your Slurm_ script file by::

  sbatch scriptfile

See the above mentioned pages for information about writing Slurm_ script files, which may contain a number of batch job parameters.
See the sbatch_ page and this example:

.. code-block:: bash

  #!/bin/bash
  #SBATCH --mail-type=ALL
  #SBATCH --mail-user=<Your E-mail>  # The default value is the submitting user.
  #SBATCH --partition=xeon24el9
  #SBATCH -N 2      # Minimum of 2 nodes
  #SBATCH -n 48     # 24 MPI processes per node, 48 tasks in total, appropriate for xeon24el9 nodes
  #SBATCH --time=1-02:00:00
  #SBATCH --output=mpi_job_slurm_output.log
  #SBATCH --error=mpi_job_slurm_errors.log

It is recommended to **omit** the mail-user_ line, in which case mails will be delivered to your default mailbox.
If you use a mail-user_ address outside of DTU (for example, Gmail_), you may have to look for any missing mails in the *Spam* folder.

It is **strongly recommended** to specify both nodes and tasks numbers so that jobs will occupy entire nodes (see `Compute node partitions`_).
For selecting the correct number of **nodes** and **tasks** (cores) see the sbatch_ man-page items::

  -N, --nodes=<minnodes[-maxnodes]>    # Request that a minimum of minnodes nodes be allocated to this job. A maximum node count may also be specified with maxnodes. If only one number is specified, this is used as both the minimum and maximum node count...
  -n, --ntasks=<number>                # Number of tasks

You may validate your batch script, and return an estimate of when a job would be scheduled to run::

  sbatch --test-only <scriptfile>  # No job is actually submitted.

You can select a specific node partition (see `Compute node partitions`_) with lines in the script (or on the command line):

* Select the 24-core nodes in the *xeon24el9 partition*::

  #SBATCH --partition=xeon24el9

* Select the 24-core nodes in the *xeon24el9 partition* which also have **512 GB RAM** memory::

  #SBATCH --partition=xeon24el9_512

.. _sbatch: https://slurm.schedmd.com/sbatch.html
.. _squeue: https://slurm.schedmd.com/squeue.html
.. _sinfo: https://slurm.schedmd.com/sinfo.html
.. _scancel: https://slurm.schedmd.com/scancel.html
.. _scontrol: https://slurm.schedmd.com/scontrol.html
.. _mail-user: https://slurm.schedmd.com/sbatch.html#OPT_mail-user
.. _Gmail: https://en.wikipedia.org/wiki/Gmail

If you have permission to charge jobs to another (non-default) account, jobs can be submitted like::

  sbatch -A <account>

To delete a job use scancel_::

  scancel <jobid>

To hold or release a jobid *xxx* use the scontrol_ command::

  scontrol hold xxx 	Hold a job
  scontrol release xxx 	Release a held job

View status of jobs and nodes
-----------------------------

You can view your jobs (running, pending, etc.) with squeue_ like these examples::

  squeue -u $USER
  squeue -u $USER -t running
  squeue -u $USER -t pending

To get information about the status of the compute nodes running your jobs,
use the pestat_ command::

  pestat -u $USER

The pestat_ lists usage of CPU cores, RAM memory, GPUs (if used), and the current CPU load with 1 line per node.
To see all the possible pestat_ options::

  pestat -h

You may use this information to determine if your jobs are behaving correctly in terms of CPU and memory resources.

.. _pestat: https://github.com/OleHolmNielsen/Slurm_tools/tree/master/pestat

.. _User_limits:

User limits on batch jobs
-------------------------

Slurm_ has been configured with several limits_ parameters, for example:

* ``MaxSubmitJobs``: Maximum number of jobs in a pending or running state for the user.
  This means that batch job submissions which would exceed the user's
  ``MaxSubmitJobs`` limit will be rejected with a message::
  
    sbatch: error: AssocMaxSubmitJobLimit

It may happen that some jobs will be in a pending state due to limits_ imposed on the user's account.
The typical reasons for a job not starting are that the following limits could be exceeded:

* ``AssocGrpCpuLimit``: Limit on the number of CPU cores.
* ``AssocGrpCPURunMinutesLimit``: Limit on the number of CPU cores multiplied by the minutes of wallclock time requested.
* ``AssocGrpNodeLimit``: Limit on the number of compute nodes.
* ``MaxJobsAccrue``: Maximum number of pending jobs able to accrue age priority

See `Association specific limits`_ and `QOS specific limits`_ in the limits_ page for further details.

Use the following command to display the limits currently in effect for your userid::

  showuserlimits

Use ``showuserlimits -h`` to see all options.
For example, to display the number of CPUs limit or the ``MaxSubmitJobs`` limit::

  showuserlimits -l GrpTRES -s cpu
  showuserlimits -l MaxSubmitJobs

.. note::
   Newly created users will have some lower limits for the first 30 days in order to prevent erroneous and bad usage of the system.

.. _limits: https://slurm.schedmd.com/resource_limits.html
.. _Association specific limits: https://slurm.schedmd.com/resource_limits.html#assoc
.. _QOS specific limits: https://slurm.schedmd.com/resource_limits.html#qos

Fairshare usage
---------------

We have defined the following Slurm_ FairShare_ default parameters:

.. list-table::
  :header-rows: 1
  :widths: 4 4

  * - User type
    - FairShare
  * - VIP/PhD
    - 3%
  * - Student
    - 2%
  * - Faculty
    - 5%
  * - Guest/external
    - 1%

To display job FairShare_ priority values use::

  sprio -l -u $USER

.. _FairShare: https://slurm.schedmd.com/priority_multifactor.html#fairshare

Job arrays
----------

`Job arrays`_ offer a mechanism for submitting and managing large collections of similar batch jobs quickly and easily.
`Job arrays`_ will have some `additional environment variables <https://slurm.schedmd.com/job_array.html#env_vars>`_
set which help you manage your `Job arrays`_.

The array index values are specified using the ``--array`` or ``-a`` option of the ``sbatch`` command. 
The option argument can be specific *array index values*, a *range of index values*, and an optional *step size* as shown in the `Job arrays`_ page. 
Jobs which are part of a job array will have the environment variable ``SLURM_ARRAY_TASK_ID`` set to its array index value.

See some array usage examples in the `Job arrays`_ page.
A simple example of using `sbatch arrays`_ is::

  sbatch --array=0-15 <your-script>

Please note that `Job arrays`_ are subject to the same :ref:`User_limits` as ordinary batch jobs.

.. _Job arrays: https://slurm.schedmd.com/job_array.html
.. _sbatch arrays: https://slurm.schedmd.com/sbatch.html#OPT_array

Viewing completed or failed job information
-------------------------------------------

After your job has completed (or terminated), you can view job accounting data from the Slurm_ database.
We recommend the ``showjob`` command (located in ``/usr/local/bin``), which prints a nicely formatted summary of a job::

  showjob <jobid>

The argument may also be a job array task in the form ``<jobid>_<arraytaskid>``.
The ``showjob`` command works for both running and completed jobs.

If you need further information, for example a list of all failed or cancelled jobs within a given time interval,
please see the sacct_ command documentation.

.. _sacct: https://slurm.schedmd.com/sacct.html

Correct usage of node types
===========================

.. warning::
   Job scripts that do not use CPU cores or GPUs correctly may be rejected at submit time or be cancelled by the administrators.

Usage of multi-CPU nodes
------------------------

The most modern compute nodes with many CPU cores should be utilized fully by the batch jobs::

  epyc96el9 node jobs should utilize 96 CPU cores per node
  xeon56el9 node jobs should utilize 56 CPU cores per node
  xeon40el9 node jobs should utilize 40 CPU cores per node

If you have jobs that utilize **less than 40 CPU cores per node**, we request that you use the older compute nodes::

  xeon24el9 nodes permit jobs using 1-24 CPU cores on 1 node
  xeon24el9 node jobs should utilize 24 CPU cores per node, but only in case 2 or more nodes are requested

Please see also the list of `Compute node partitions`_.

Usage of BIG memory nodes
-------------------------

We have installed 4 **BIG memory** nodes for special applications used by selected groups.
These nodes have 4096 GB (4 TB) of RAM memory,
and it is expected (required) that all jobs submitted to the ``xeon32el9`` partition will use **at least 768 GB** of RAM memory
and/or use the large scratch disk space.
Jobs using up to 768 GB of RAM memory should use one of the other `Compute node partitions`_.
Partial-node jobs are permitted in the ``xeon32el9`` partition.

See :ref:`compute_node_tmp` for details about local scratch disk and ``/tmp`` behavior.

Here are some special instructions for submitting jobs to the ``xeon32el9`` partition:

- Memory must **always** be specified in the Slurm_ submit script.
  Memory can be specified in either of two ways: ``--mem=xx`` for the total memory requirement of the job or ``--mem-per-cpu=xx`` for memory per CPU allocated in the job.
- Any job can ask for up to 4 TB of memory even if it does not require all of the CPU cores, for example::

    #SBATCH --mem=3000GB
    #SBATCH -n 4

  Here, Slurm_ will allocate 4 cores and 3 TB of memory.
  This means that another job can run on the same node utilizing at most the remaining 28 cores and 1 TB of memory.

Usage of GPU compute nodes
--------------------------

Please do not use the GPU partitions unless your group has been authorized to use GPUs.
The appropriate :ref:`login nodes <Login_nodes>` for each GPU partition are listed in the :ref:`compute_node_partitions` table.

.. note::
   The partition ``sm3090el9_devel`` with only 1 node (9 GPUs) is dedicated to software development and brief testing of GPU jobs.
   Please do not use more than 2 GPUs per job.
   **Production jobs** are not permitted in this partition!

The appropriate :ref:`login nodes <Login_nodes>` must be used to build software for GPUs, since they have the same CPU architecture as the GPU-nodes.
GPU-specific software modules will only be provided on GPU-compatible nodes.

NVIDIA's CUDA_ software is available as a module on the :ref:`login nodes <Login_nodes>` and compute nodes::

  $ module avail CUDA/

Batch jobs submitted to the GPU nodes **must request GPU resources**!  
Jobs that only use CPUs without using GPUs are **not permitted**.
Partial node jobs are permitted in the GPU partitions.

You must include batch job statements for specifying correct numbers of CPUs and GPUs.
Since the nodes in the ``sm3090el9`` partitions have 10 GPUs each and 80 "virtual" CPU cores, 
you **must** submit jobs with 80/10 = **8 CPUs per GPU**::

  #SBATCH -n 8

Please **do not specify memory** for your jobs!  
In stead, request the correct number of CPUs.
Please remember that some GPU nodes have only limited RAM memory (192 GB for 10 GPUs in some ``sm3090el9`` nodes),
so each GPU is only allowed to use 19 GB memory.

For example, to submit a batch job to 1 GPU on 8 CPU cores of a node in the ``sm3090el9`` partition::

  #SBATCH --partition=sm3090el9
  #SBATCH -N 1-1
  #SBATCH -n 8
  #SBATCH --gres=gpu:1

Similarly, the nodes in the ``a100el9`` partition have 4 A100_ GPUs each and 128 "virtual" CPU cores,
so you should request 32 CPU cores per GPU.

The nodes in the ``h200el9`` partition have 4 H200_ GPUs each and 96 "virtual" CPU cores,
so you should request 24 CPU cores per GPU.

For further Slurm_ information see the GRES_ page.

.. _CUDA: https://en.wikipedia.org/wiki/CUDA
.. _GRES: https://slurm.schedmd.com/gres.html

Software environment modules
============================

Introduction to software modules
--------------------------------

The classical problem of maintaining multiple versions of software packages and compilers is solved using `Software Modules`_.

Niflheim uses the Lmod_ implementation of software environment modules (we do not use the *modules* command which might be supplied by the OS).
For creating modules we support the `EasyBuild modules`_ build and installation framework.

The Lmod_ command ``module`` (and its brief equivalent form ``ml``) is installed on all nodes.

Read the `Lmod User Guide`_ to learn about usage of modules.
For example, to list available modules the following commands are identical::

  module avail
  ml av

You can load any available module like in this example::

  module load GCC
  ml GCC

If you work on different CPU architectures, it may be convenient to turn off Lmod_'s caching feature by::

  export LMOD_IGNORE_CACHE=1

.. warning::
   With a software module system there is an important advice:
   Do **NOT** manually modify the environment variable ``LD_LIBRARY_PATH``.

.. _Lmod User Guide: https://lmod.readthedocs.io/en/latest/010_user.html


Loading complete toolchains
---------------------------

The modules framework at the :ref:`niflheim` includes a number of convenient toolchains_ built as `EasyBuild modules`_.
We currently provide these toolchains_:

* The **foss** toolchain provides **GCC, OpenMPI, OpenBLAS/LAPACK, ScaLAPACK(/BLACS), FFTW**.

  Getting information and loading the toolchain::

    module whatis foss
    module avail foss/
    module load foss/2025b
    module list

* The **intel** toolchain provides `Intel compilers`_ (oneAPI), the Intel MKL_ Math Kernel library, and the `Intel MPI`_ message-passing library.

  Getting information and loading the toolchain::

    module whatis intel
    module avail intel/
    module load intel/2025b
    module list

.. warning::
   You **MUST NOT** mix old and new modules!
   If you get warnings such as::

     The following have been reloaded with a version change:
       1) GCCcore/12.3.0 => GCCcore/14.3.0

   then you are mixing toolchains!
   Strange problems and code crashes are almost guaranteed!

.. _toolchains: https://easybuild.readthedocs.io/en/latest/eb_list_toolchains.html
.. _Intel MPI: https://www.intel.com/content/www/us/en/developer/tools/oneapi/mpi-library.html
.. _Intel compilers: https://www.intel.com/content/www/us/en/developer/tools/oneapi/dpc-compiler.html

Some notes about modules
------------------------

Matplotlib
..........

Matplotlib_ has a term called a `Matplotlib backend`_ and you can specify it by::

  export MPLBACKEND=module://my_backend 

If Matplotlib_ cannot start up, in some cases you have to turn the `Matplotlib backend`_ off by::

  unset MPLBACKEND

.. _Matplotlib: https://matplotlib.org/
.. _Matplotlib backend: https://matplotlib.org/stable/users/explain/figure/backends.html

Intel VTune Profiler
....................

We have installed a module for the Intel VTune_ Profiler::

  module avail VTune
  module load VTune

Please read the `VTune documentation`_.

.. _VTune: https://www.intel.com/content/www/us/en/developer/tools/oneapi/vtune-profiler.html
.. _VTune documentation: https://www.intel.com/content/www/us/en/developer/tools/oneapi/vtune-profiler-documentation.html

Need additional modules?
------------------------

Please send your requests for additional modules to the :ref:`Niflheim_support` E-mail. 
We will see if `EasyBuild modules`_ are already available.

Building your own modules
-------------------------

It is possible for you to use your personal modules in addition to those provided by the :ref:`niflheim` system.
If you use `EasyBuild modules`_ you can define your private module directory in your home directory and prepend it to the already defined modules::

  mkdir $HOME/modules
  export EASYBUILD_PREFIX=$HOME/modules
  module use $EASYBUILD_PREFIX/modules/all
  module load EasyBuild

and then build and install `EasyBuild modules`_ into ``$HOME/modules``.
If you need help with this, please write to the :ref:`Niflheim_support` E-mail. 

.. _Lmod: https://lmod.readthedocs.io/en/latest/

Please note that the :ref:`niflheim` is a heterogeneous cluster comprising several generations of CPUs,
where the newer ones have CPU instructions which don't exist on older CPUs.
Therefore code compiled on a new CPU may crash if executed on an older CPU.
However, the `Intel compilers`_ should generate multiple versions of machine code which may automatically select the correct code at run-time.

If you compile code for the "native" CPU-architecture, it is proposed that you compile separate versions for each CPU architecture.
For your convenience we offer a system environment variable which you may use to select the correct CPU architecture::

  [ohni@svol ~]$ echo $CPU_ARCH
  skylake_el9

The Skylake_ architecture corresponds to the ``xeon40el9`` compute nodes.
You can check which CPU architecture the GCC compiler detects on the current node::

  module load GCC
  gcc -march=native -Q --help=target | grep march | awk '{print $2}'
  skylake-avx512

or use the cpuid_ command::

  cpuid -1 | grep '(synth)'

.. _cpuid: http://www.etallen.com/cpuid.html

GPAW and ASE software on Niflheim
=================================

Prebuilt software modules for GPAW_ and ASE_ are available on Niflheim.
List the modules by::

  $ module avail GPAW/ ASE/ 

It is recommended to read the `Platforms and architectures <https://gpaw.readthedocs.io/platforms/platforms.html>`_ page
for different ways to use GPAW_ and ASE_ on Niflheim.

.. _ASE: https://ase-lib.org/


Python virtual environments
===========================

You can make virtual environments (venv_) combining the Niflheim-optimized
software modules with other Python packages installed in your venv.

1. Load the right version of Python and create the virtual environment
   with the ``--system-site-packages`` option::

     module load Python/3.13.5-GCCcore-14.3.0
     python -m venv --system-site-packages my_venv_name

2. Edit the ``bin/activate`` file in your virtual environment, and
   insert lines loading the desired modules near the top of the file

   ``my_venv_name/bin/activate``::

      # This file must be used with "source bin/activate" *from bash*
      # You cannot run it directly
      module purge
      module load matplotlib/3.10.5-gfbf-2025b
      module load JupyterNotebook/7.4.7-GCCcore-14.3.0
      
      deactivate () {

.. note::
   This works well with Python from the 2025b toolchain.  But
   if you use older versions of our Python modules, then packages in the
   modules will override packages you install in your venv, which is
   *not* what you want.

Jupyter Notebook on Niflheim
============================

`Jupyter Notebook`_ software modules are available on Niflheim.
See the separate :ref:`Jupyter_on_Niflheim` page for how to start a Jupyter Notebook server on a login node
and connect to it from DTU Physics, or from elsewhere on a Linux, macOS or Windows PC,
and how to use a Python virtual environment (venv_) as a Jupyter kernel.

.. _Jupyter Notebook: https://jupyter-notebook-beginner-guide.readthedocs.io/en/latest/what_is_jupyter.html

Containers on Niflheim
======================

Containers_ for virtual operating system and software environments have become immensely popular.
The most well-known Containers_ system is Docker_, and huge numbers of Containers_ have been created for this environment.
Containers_ are well suited to running one or two applications non-interactively in their own custom environments.
Containers_ share the underlying Linux_ kernel of the host system, so only Linux_ Containers_ can exist on a Linux_ host.

However, Docker_ is not well suited for a shared multi-user system, let alone an HPC supercomputer system, primarily due to security issues and performance issues with parallel HPC applications.
Please see the `Apptainer security`_ page.

A Containers_ technology created for HPC is Apptainer_ (previously known as Singularity_).
Apptainer_ assumes (more or less) that each application will have its own container. 
Apptainer_ assumes that you will have a build system where you are the root user, but that you will also have a production system where you may not be the root user.

Please consult the `Apptainer documentation`_ for further information.
There is a *Singularity video tutorial* on the Apptainer_ homepage.
For system administrators there are some useful pages
`Admin Quick Start <https://docs.sylabs.io/guides/latest/admin-guide/admin_quickstart.html>`_
and
`User Namespaces & Fakeroot <https://docs.sylabs.io/guides/latest/admin-guide/user_namespace.html>`_.

.. _Containers: https://cloud.google.com/containers/
.. _Docker: https://www.docker.com/
.. _Apptainer: https://apptainer.org/
.. _Apptainer security: https://apptainer.org/docs/user/main/security.html
.. _Apptainer documentation: https://apptainer.org/docs/user/latest/
.. _Singularity: https://en.wikipedia.org/wiki/Singularity_(software)

Apptainer on Niflheim
---------------------

We have installed Apptainer_ (current version: 1.5 from EPEL_) as RPM packages.

If you have root privilege on your personal Linux_ PC, you may want to make an Apptainer_ installation locally on the PC.
Finished containers can be copied to Niflheim, and executing Apptainer_ containers is as a **normal user** without any root privilege at all!

Please note that you must build containers within a **local file system** (not a shared file system like NFS where root access is prohibited).

Docker_ containers can be executed under Apptainer_.
For example, make a test run of a simple Docker_ container from DockerHub_::

  apptainer run docker://godlovedc/lolcow

You can run many versions of RockyLinux_ Docker_ containers from the `Rocky Linux library <https://hub.docker.com/_/rockylinux>`_, for example a Rocky Linux 9 container::

  apptainer run docker://rockylinux:9

Ubuntu_ Linux_ may be run from the `Ubuntu library <https://hub.docker.com/_/ubuntu>`_::

  apptainer run docker://ubuntu:24.04

Application codes may also be on DockerHub_, for example an `OpenFOAM container <https://hub.docker.com/u/openfoam>`_ can be run with::

  apptainer run docker://openfoam/openfoam11-paraview510

.. _EPEL: https://fedoraproject.org/wiki/EPEL
.. _DockerHub: https://hub.docker.com/
.. _Ubuntu: https://en.wikipedia.org/wiki/Ubuntu

Apptainer batch jobs
--------------------

You can submit normal Slurm_ batch jobs to the queue running Apptainer_ containers just like any other executable.

An example job script running a container image ``lolcow.sif``::

  #!/bin/sh
  #SBATCH --mail-type=ALL
  #SBATCH --partition=xeon24el9
  #SBATCH --time=05:00
  #SBATCH --output=lolcow.%J.log
  apptainer exec lolcow.sif cowsay 'How did you get out of the container?'

To run a Apptainer_ container in parallel on 2 nodes and 10 CPU cores with MPI use the following lines::

  #SBATCH -N 2-2
  #SBATCH -n 10
  module load OpenMPI
  mpirun -n $SLURM_NTASKS apptainer exec lolcow.sif cowsay 'How did you get out of the container?'

Visual Studio Code
==================

The *Visual Studio Code* (`VS Code`_) editor can be used on your personal desktop and make remote SSH connections to the Niflheim :ref:`login nodes <Login_nodes>`.

The DTU `course 02002/02003: Computer Programming <https://02002.compute.dtu.dk/index.html>`_
has some material in the page `Using VSCode <https://02002.compute.dtu.dk/vscode/index.html>`_.

There is a bug with remote SSH connections from `VS Code`_ which will leave processes behind on the remote server,
even after you quit `VS Code`_, see `VS Code bug 8546`_.
The workaround is to add to your `VS Code`_ file ``settings.json`` the line::

  "remote.SSH.useLocalServer": true 

Enabling ``useLocalServer`` will be the default in the future, but hasn't happened yet due to some issues on Windows SSH servers.

The `Settings editor`_ is the UI that lets you review and modify setting values that are stored in a ``settings.json`` file. 
The location is documented in `Settings file locations <https://code.visualstudio.com/docs/getstarted/settings#_settings-file-locations>`_.

.. _VS Code: https://code.visualstudio.com/
.. _VS Code bug 8546: https://github.com/microsoft/vscode-remote-release/issues/8546
.. _Settings editor: https://code.visualstudio.com/docs/getstarted/settings#_settingsjson

Pages for system administrators
===============================

* `Slurm batch queueing system <https://wiki.fysik.dtu.dk/Niflheim_system/SLURM>`_.
* `Cornelis Networks Omni-Path network fabric <https://wiki.fysik.dtu.dk/Niflheim_system/OmniPath>`_.
* `EasyBuild software for environment modules on the RHEL Linux family <https://wiki.fysik.dtu.dk/Niflheim_system/EasyBuild_modules>`_.
