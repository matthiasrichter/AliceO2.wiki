This page describes a prototype setup for running a distributed HLT TPC reconstruction in the AliceO2 framework.

- combination of the EPN scheduler (Alexeys heartbeat version) and the aliceHLTwraper
- using AliRoot HLT implementation of TPC tracking.
- using raw cluster binary files for input


Current setup

4 Cluster Publishers on each of the 9 FLP nodes
-> 1 relay, merges data of one node to 1 output
   -> 1 FLP device
      -> 4 EPN devices
         -> 4 Trackers, one connected to every EPN
            -> 1 Track Merger
               -> 1 FileWriter

I'm using a modified version of the test script which is in github,
details below. For the moment I have been publishing the data at the
rate of 1 Hz, nothing special.

Setup:
------
The AliceO2Group/AliceO2/dev branch needs to be merged with Alexeys code

Additional comment from Alexey:
>
The linked branch (cluster2tracker) varies slightly from my main development branch (FLP2EPN-distributed).
The difference is that in the FLP2EPN-distributed branch the data flow is triggered by the sampler, which is sending only a synchronizing signal, not the data. The data is created in the FLP to reduce load on the test setup and simplify a little for the tests). Also sampler has some other functionality that I am adding right now for timing tests. For example, measuring the round trip time from sampler to EPN - EPN sends a signal back to sampler when all timeframe parts are collected. This would be otherwise difficult to measure in a distributed setup without clock sync.
>
>
In the cluster2tracker branch I modified this setup so that the FLP receives the data, in this case from the tracker, and not just the signal.


    git remote add https://github.com/rbx/AliceO2
    git branch --track cluster2tracker rbx/cluster2tracker
    git checkout cluster2tracker
    git merge dev

Environment on the dev cluster
------------------------------
on the hltdev cluster in /home/richter/workdir/epn-schedule-rundir

The following files and directories are required:

    cluster-relay-to-tracker.sh # start script
    data                        # (link to) data directory
    nodelist.sh                 # definition of nodes
    setup.sh                    # environment setup


The data directory contains configuration files for all publishers and
the binary files. Also the OCDB copy is needed here. You can find such
data directories in /home/richterm/workdir/alfa-rundir

There is also a self-contained tar file
/home/richterm/workdir/alfa-rundir/epn-schedule-rundir.tgz

The archive contains all what you need, and the original start scripts
from Alexey. The setup.sh script needs to be adjusted if you want to run
with your build.

Running:
--------
Create the rundir and simply start ./cluster-relay-to-tracker.sh from
there on the hltdev head node

The script creates a screen session for every process, does ssh to the
node, switches to the rundir and sources the setup, then starts the
process. 

    # List of screens
    screen -ls
    # connecting to a screen
    screen -r GlobalMerger

Troubleshooting:
----------------
- make sure that the ssh key of all nodes is in ~/.ssh/known_hosts, you
have have to logon to all nodes at least once
- if (some of) the screens are missing in the list, the processes have
terminated. Check if the rundir is correctly set up with setup.sh and
data link
- if a particular screen is missing you can run the script in 'print'
mode, ./cluster-relay-to-tracker.sh --print-commands
search for the command, logon to the particular node and execute the
command there, so you get the output and whats going on
- if the component complains about missing OCDB objects, check the
location of the OCDB, it is determined by the variable ALIHLT_HCDBDIR in
setup.sh

