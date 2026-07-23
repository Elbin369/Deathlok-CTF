DeathLock CTF – Official Write-up

Overview
DeathLock CTF is a beginner-friendly challenge that introduces common cybersecurity concepts through practical tasks.
During this room, players will practice Linux commands, steganography, password cracking, hash analysis, Git forensics, archive analysis, and audio analysis to recover three hidden flags.

Step 1 – Download the Challenge
Download the provided archive: challenge.tar
Extract the archive:
tar -xvf challenge.tar
A folder named HereWeGo will be created.
Navigate into it.
Inside, you will find:
Thanos.jpeg
TryToOpen.zip
WhoIsArriving.zip

Step 2 – Recover Flag 1
The first challenge begins with Thanos.jpeg.
Check whether the image contains hidden data.
steghide info Thanos.jpeg
Extract the hidden file.
steghide extract -sf Thanos.jpeg
The image requires a passphrase.
Recover the passphrase using a dictionary attack.
stegcracker Thanos.jpeg /usr/share/wordlists/rockyou.txt
After obtaining the correct passphrase, extract the hidden data again.
The extracted file reveals:
Flag 1
A clue required for the next challenge.

Step 3 – Unlock WhoIsArriving.zip
The clue indicates that the password is not plain text.
The password is the MD5 hash of the provided keyword.
Generate the MD5 hash.
Example:
echo -n "keyword" | md5sum
Use the generated hash as the password to unlock:
WhoIsArriving.zip

Step 4 – Recover Flag 2
Inside the extracted archive is a folder named:
Project
Navigate into the folder.
Check for hidden files.
ls -la
A hidden Git repository is present.
.git
View the commit history.
git log
Inspect the commit.
git show
The second flag is hidden inside the Git history.
Capture Flag 2.

Step 5 – Unlock TryToOpen.zip
Inside WhoIsArriving.zip, locate:
password.txt
Use the discovered password to unlock:
TryToOpen.zip
After extraction, you will find:
audio
FindMe.7z

Step 6 – Analyze the Audio
Open the audio file using an audio analysis tool such as Audacity.
Inspect the waveform or spectrogram.
A hidden keyword/password can be recovered from the audio.
Use this password to unlock:
FindMe.7z

Step 7 – Recover Flag 3
After extracting FindMe.7z, two files are available.
password.txt
Flag3.7z
The password file contains a hash.
Identify and crack the hash.
Once the password is recovered, unlock:
Flag3.7z
The archive contains the final flag.
Submit Flag 3 to complete the room.


Skills Covered
Linux File Navigation
TAR Archive Extraction
Steganography
Password Cracking
Hash Analysis
Git Forensics
Hidden Files Investigation
Audio Analysis
Archive Extraction

Flags
✅ Flag 1 – Hidden inside the image.
✅ Flag 2 – Hidden inside Git history.
✅ Flag 3 – Hidden inside the final encrypted archive.
