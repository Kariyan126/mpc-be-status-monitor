## Fork Information

This repository is a modified version of MPC-BE.

Original project:
https://github.com/Aleksoid1978/MPC-BE

This fork adds custom features including:

- Added playback state monitoring via WM_COPYDATA
- Improved external control communication
- Added IPC-based playback monitoring

All original copyrights belong to their respective owners.

This project continues to be distributed under the GPL v3 license.

## Additional Commands
I added some commands from host to MPC.
- CMD_GETFILENAME
- CMD_GETDURATION
- CMD_GETVOLUME
- CMD_SET_VOLUME

### CMD_GETFILENAME
Ask for the filename

### CMD_GETDURATION
Ask for the duration

### CMD_GETVOLUME
Ask for the volume

### CMD_SET_VOLUME
Set the volume of app
