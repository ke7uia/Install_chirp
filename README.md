# Install_chirp

---

Linux Install of chirp 
## Remove chirp  
- sudo apt remove chirp
- pipx unstall chirp
- sudo apt update
- sudo apt install python3-wxgtk4.0 pipx
- pipx install --system-site-packages ./chirpyyyymmdd.whl

## (Get this file from the chirp download)
- Download the latest CHIRP-next build here
- For Linux
  - https://archive.chirpmyradio.com/chirp_next/next-20260619/chirp-20260619-py3-none-any.whl
- For Windows
  - https://archive.chirpmyradio.com/chirp_next/next-20260619/chirp-next-20260619-installer.exe
  
## Location of the executable
- This puts the chirp file into:
- .local/bin/chirp
  - This location should be in your path
  - try this command:
    - pipx ensurepath
## Add user to this group
- sudo usermod -a -G $(stat -c %G /dev/ttyUSB0) $USER

---
