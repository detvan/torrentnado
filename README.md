```text
 #######                                                                      
    #     ####  #####  #####  ###### #    # ##### #    #   ##   #####   ####  
    #    #    # #    # #    # #      ##   #   #   ##   #  #  #  #    # #    # 
    #    #    # #    # #    # #####  # #  #   #   # #  # #    # #    # #    # 
    #    #    # #####  #####  #      #  # #   #   #  # # ###### #    # #    # 
    #    #    # #   #  #   #  #      #   ##   #   #   ## #    # #    # #    # 
    #     ####  #    # #    # ###### #    #   #   #    # #    # #####   ####  
```

# Install
```bash
$ mkdir -p ~/venvs/torrentnado
$ python -m venv ~/venvs/torrentnado
$ source ~/venvs/torrentnado/bin/activate

(torrentnado) ... $ git clone git@github.com:detvan/torrentnado.git
(torrentnado) ... $ pip install --upgrade -r requirements.txt

(torrentnado) ... $ python3 torrentnado.py --help
(torrentnado) ... $ python3 torrentnado.py --torrent ubuntu-24.04.3-live-server-amd64.iso.torrent
```

# Deactivate
```bash
(torrentnado) ... $ deactivate 
```

# Uninstall
```bash
(torrentnado) ... $ deactivate 
rmdir /s /q ~/venvs/torrentnado
``` 


# Credits to all contributors to PyBitTorrent repo
Forked from https://github.com/gaffner/PyBitTorrent
