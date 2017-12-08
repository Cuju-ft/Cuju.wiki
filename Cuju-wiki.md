# Welcome to the Cuju wiki!

# Cuju System Architecture
![Cuju Arch](https://i.imgur.com/1uBnbcM.png)
## Initialize Cuju
## Backup Channel 
### QIOChannel Primary
### QIOChannel Slave
## Live Migration Backup
## Hrtimer
## Timer Function (Snapshot)
## Hold Output
### Net (event-tap)
### Block device (templist)
## Dirty Track
### Guest RAM
### Device state dirty
## Backup Transfer
### Primary Transfer
### Fine-grained dirty region tracking
### Slave Receive
## Flush Output
## Failover (Load VM, trans_close) 