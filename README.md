
# 🐧 Linux Commands Cheat Sheet – Read-Style


==========================================
        🐧 Linux Commands Cheat Sheet
==========================================

--- Terminal & Navigation ---
logout / exit                 : Log out from terminal
ls Music/                     : List contents of the Music directory

--- Output Redirection ---
ls /jjaja > out 2> error      : Redirect stdout to 'out', stderr to 'error'
ls /jjaja >> out 2>> error    : Append stdout to 'out', stderr to 'error'
ls /jahaj &> file             : Redirect both stdout & stderr to 'file'
ls /jahaj &>> file            : Append both stdout & stderr to 'file'
ls /jaja > out 2>/dev/null    : Redirect stdout to 'out', discard errors

--- Multimedia ---
vlc dir/file                  : Play video/audio with GUI
cvlc dir/file                 : Play video/audio without GUI
feh picture                   : Display image

--- Web & Search ---
googler query                 : Google search from terminal
w3m site                      : Browse website in terminal

--- Vim Essentials ---
o                             : Open new line below
O                             : Open new line above
x                             : Delete character
v                             : Visual mode (select char)
V                             : Visual line mode
Ctrl + v                      : Visual block mode
u                             : Undo
G                             : Go to last line
gg                            : Go to first line
:.,%d                         : Delete lines (current & all)
:set number                    : Show line numbers
:1                            : Go to line 1
yy                            : Copy line
p                             : Paste
dd                            : Cut line
:w newfile                     : Save as new file
:r file                        : Insert file content
:! ls                          : Run shell command
:.! ls                         : Replace line with command output

--- File & Directory Management ---
mkdir file; cd file            : Create directory and enter it

--- Compression & Archiving ---
gzip file / bzip2 file / xz file         : Compress
gzip -d file / bzip2 -d file / xz -d file : Decompress
gunzip file / bunzip2 file / unxz file    : Decompress
tar -cf newfile.tar etc/                 : Archive
tar -xf newfile.tar                      : Extract archive
tar -cfv newfile.tar etc/                : Archive with verbose
tar -czf newfile.tar.gz etc/             : Compress & archive
tar -xzf file.tar.gz                      : Extract compressed archive

--- Links ---
ln file newfile                  : Hard link
ln -s file newfile               : Symbolic link

--- File Info ---
ls -I pattern                     : List files excluding pattern
stat file                        : Show detailed info

--- Process Management ---
ps                 : Display current processes
ps a               : Display all processes for terminal
echo $$            : Show PID of current Bash
ps au              : Display user, CPU, RAM usage
ps aux             : Show all users, CPU, RAM, and background services
kill <PID>         : Terminate a process by PID
kill -<signal> <PID>: Send specific signal (e.g., SIGKILL)
ps -ef | less      : Display all processes with pagination
ps fax             : Display tree of processes
pstree             : Alternative tree view of processes
pgrep <command>    : Show PID(s) of a command
pidof <command>    : Same as pgrep
pkill <command>    : Kill process by name (e.g., pkill nano)
Ctrl + Z           : Stop (suspend) process
jobs               : Show background/suspended jobs
fg %<number>       : Bring job to foreground
bg %<number>       : Resume job in background
firefox &          : Launch process in background
top / htop         : Interactive process monitor
uptime             : Show system running time
nice -n <num> proc : Start process with priority
renice <num> -p PID: Change priority of running process

--- systemctl ---
systemctl start <service>       : Start service
systemctl stop <service>        : Stop service
systemctl restart <service>     : Restart service
systemctl reload <service>      : Reload service config
systemctl status <service>      : Show status

# Enable / Disable at Boot
systemctl enable <service>      : Enable at boot
systemctl disable <service>     : Disable at boot
systemctl is-enabled <service>  : Check if enabled

# System Control
systemctl reboot                 : Reboot system
systemctl poweroff               : Power off system
systemctl suspend                : Suspend system
systemctl hibernate              : Hibernate system

# Units Monitoring
systemctl list-units             : Show active units
systemctl list-unit-files        : Show all unit files
systemctl show <service>         : Full details of a unit

# Advanced Commands
systemctl mask <service>         : Prevent service from starting
systemctl unmask <service>       : Remove mask
systemctl daemon-reload          : Reload systemd configuration

==========================================

