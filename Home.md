Welcome to the pyosm wiki!

# Requirements #
 - tmux > 1.8 [tmux compilation procedure](https://gist.github.com/niun/9804349)
 - python 2.7

OpenSim.ini file must not be indented.

# Installation #

## Folders organization ##

    /home/username/opensimulator
    /home/username/opensimulator/pyosm
    /home/username/opensimulator/oar
    /home/username/opensimulator/iar
    /home/username/opensimulator/sims
    /home/username/opensimulator/sims/mysim.sim
    /home/username/opensimulator/sims/mysim.sim/etc
    /home/username/opensimulator/sims/mysim.sim/etc/OpenSim.exe.config
    /home/username/opensimulator/sims/mysim.sim/etc/OpenSim.ini
    /home/username/opensimulator/sims/mysim.sim/etc/Regions.ini
    /home/username/opensimulator/sims/mysim.sim/bin
    /home/username/opensimulator/sims/mysim.sim/bin/OpenSim.exe
    /home/username/opensimulator/sims/mysim.sim/log
    /home/username/opensimulator/sims/mysim.sim/log/OpenSim.log
    /home/username/opensimulator/sims/mysim.sim/log/OpenSimStats.log
    /home/username/opensimulator/sims/mysim.sim/log/tmux.log

use simlinks for config files

    cd /home/username/opensimulator/sims/mysim.sim/bin
    rm OpenSim.ini
    rm OpenSim.exe.config
    ln -s ../etc/OpenSim.ini .
    ln -s ../etc/OpenSim.exe.config .
    cd Regions
    rm Regions.ini
    ln -s ../../etc/Regions.ini .

[[OpenSim.exe.config file|OpenSim.exe.config]]


## Debian 7 ##

    apt-get install python-virtualenv
    mkdir /opt/pyvenv
    virtualenv /opt/pyvenv
    cd /opt/opensim
    git clone https://github.com/ssm2017/pyosm.git
    mkdir /etc/pyosm
    nano /etc/pyosm/pyosm.ini

[[pyosm.ini file|pyosm.ini]]

    source /opt/pyvenv/bin/activate
    pip install tmuxp
    deactivate
    nano /opt/opensim/pyosmd
    chmod +x /opt/opensim/pyosmd

[[pyosmd file|pyosmd]]

    nano /opt/opensim/pyosm_daemon
    chmod +x /opt/opensim/pyosm_daemon

[[pyosm_daemon file|pyosm_daemon]]

    ln -s /opt/opensim/pyosmd /etc/init.d/
    service pyosmd start