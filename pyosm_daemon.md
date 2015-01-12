    #!/bin/bash
    source /opt/pyvenv/bin/activate
    cd /opt/opensim/pyosm
    python server.py 1> /var/log/pyosm_debug.log 2> /var/log/pyosm_error.log