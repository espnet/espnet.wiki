# Using Job scheduling system

Our recipes supports some Job scheduling systems, SGE, PBS/Torque, and Slurm, according to [Parallelization in Kaldi](https://kaldi-asr.org/doc/queue.html). By default, job run at single machine with multi processing, but if your system has any Job scheduling system, you can submit more number of Jobs with multiple machines.

## Configuration for Job scheduler

`cmd.sh` is a configuration file and it's used by `run.sh` to set some shell variables. These shell variables should be set as one of following perl scripts:

|cmd     |Backend                                  | configuration file|
|--------| :--------------------------------------:| :---------------: |
|run.pl  | Local machine (default)                 |-                  |
|queue.pl|Sun grid engine, or grid endine like tool|conf/queue.conf    |
|slurm.pl|Slurm                                    |conf/slurm.conf    |
|pbs.pl  |PBS/Torque                               |conf/pbs.conf      |
|ssh.pl  |SSH                                      |.queue/machines    |

You also need to modify the configuration file for specific job scheduler to change  command line options to submit jobs e.g. queue setting, resource request, etc. 



##
