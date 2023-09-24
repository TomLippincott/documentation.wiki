# Computational Grid

The central JHU computational grid, currently named "rockfish", is administered by [ARCH](https://www.arch.jhu.edu/), where you can also find copious official documentation.  This page serves as a brief introduction for researchers at the CDH.

## New accounts

You can request an account, tied to your JHED, at the [Rockfish website](https://coldfront.rockfish.jhu.edu/): be sure to request a *user* account, not a *PI* account.  Send your user name (i.e. JHED) to [the CDH director](mailto:tom.lippincott@jhu.edu) to be added to our allocation.

## Logging in

You connect to Rockfish from another computer's terminal using SSH (already installed on OSX/Linux, may require some setup on Windows):

```
ssh JHED@login.rockfish.jhu.edu
```

To transfer files to/from Rockfish, the most basic approach is to use SFTP, which is invoked just like SSH and starts a tiny shell where you can run commands like `get` (copy a file from Rockfish to your local system), `put` (the reverse), and many of the standard shell commands (`ls`, `cd`, etc):

```
sftp JHED@login.rockfish.jhu.edu
```

More convenient approaches to file transfer that build upon sftp will work and should probably be preferred, e.g. `rsync`.

## Directory layout

You can think of the file system as having three distinct areas (note that the paths are not very intuitive):

* /home/JHED/: Your home directory, where you initially find yourself on logging in, has a quota of 50GB.  This is the fastest part of the file system, and is regularly backed up.  You have full permissions throughout.
* /scratch4/tlippin1/data/: All major data sets are stored here, and you do *not* have write-permission, to prevent accidental corruption.
* /data/tlippin1/JHED/: For developing and running experiments, the quota is roughly 2tb per account, and it is not backed up.

To make this more intuitive, you can run the following when you first log in:

```
mkdir /data/tlippin1/JHED
ln -sf /data/tlippin1/JHED projects
ln -sf /scratch4/tlippin1/data corpora
```

This way, you can refer to the experimental project location and corpora location as meaningfully-named subdirectories of your home directory.

## Running compute-intensive commands

When you SSH from your computer to Rockfish, you are initially on a **login node**: *these are not meant for running substantial tasks!*  To get a terminal for running experiments, invoke:

```
interact -t 48:00:00
```

This will give you a terminal for 48 hours on a **compute node**, which is fundamentally the same as a login node but with resources reserved specifically for you.  The `interact` command is a convenient wrapper around the (much more flexible) [SLURM](https://slurm.schedmd.com/documentation.html) system that Rockfish uses.

## Useful configurations

### Editing and running experiments

### Setting up SSH aliases

### Configuring password-free login