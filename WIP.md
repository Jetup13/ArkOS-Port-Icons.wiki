# Tomb Raider 1

<details>
<summary>Files Needed</summary>
<br>

1. Use Steam\GOG versions (PSX and Saturn versions are also supported but I have not tested)

2. Open where Tomb Raider 1 is installed 

3. Open `dosbox.conf` with a text editor

4. Scroll down all the way to `[autoexec]` section in the `dosbox.conf` file

5. Add the following under `[autoexec]` and save

```
mount C .
        imgmount d ".\game.dat" -t iso -fs iso
        xcopy D:\DATA\ C:\DATA\
        xcopy D:\FMV\ C:\FMV\
```

6. Run `dosbox.exe`

7. Copy both `DATA` and `FMV` to your desktop

8. For audio, the .mp3 files need to be converted to .ogg

9. You can use FFmpeg to convert mp3 to ogg with 

```
for f in ./*.mp3; do ffmpeg -i "$f" -c:a libvorbis -q:a 4 "${f/%mp3/ogg}"; done
```

Or if you like using a gui, use a program like QWinFF

10. Copy the newly created ogg files to your desktop

11. PC version doesn't contain loading or title screens. You can obtain them from the PSX version

12. You can use jPSXdec or CDMage to rip images from `DELDATA` the PSX version. They need to be converted from .raw to .png

13. Create these folders in `ports\tombraider1\` in the EASYROMS partition: `audio\1`, `level\1`, `video\1`

14. Place .ogg files in the `ports\tombraider1\audio\1` folder. 

15. Place the files inside the `DATA` folder into `ports\tombraider1\level\1`. Also copy the title and loading screen .png's inside the same directory 

16. Place the files inside the `FMV` folder into `ports\tombraider1\video\1`

17. You folders should look like this

```
ports\tombraider1\audio\1\track_**.ogg or **.ogg
ports\tombraider1\level\1\*.PNG and *.PHD (or *.PSX or *.SAT if using PSX or Saturn version)
ports\tombraider1\video\1\*.RPL (or *.FMV` if using PSX/Saturn version)
OpenLara
```
</details>

# Tomb Raider 2
<details>
<summary>Files Needed</summary>
<br>

1. Use Steam\GOG versions (PSX is also supported but I have not tested)

2. Open where Tomb Raider 2 is installed

3. Locate the `music` folder. If using the Steam version, they need to be renamed and converted to .ogg. GOG version just need to be renamed

4. You can use FFmpeg to convert Steams mp3 tracks to ogg with"

```
for f in ./*.mp3; do ffmpeg -i "$f" -c:a libvorbis -q:a 4 "${f/%mp3/ogg}"; done
```

Or if you like using a gui, use a program like QWinFF

5. Files need to be renamed to `track_**.ogg` (xx representing the track number). You can use a program like File Renamer Basic to batch rename files: 

Locate the installed locations music folder. 

If using Steam version: Hit select `Delete/Remove/Insert` > in the insert field enter `track_` > click preview > select apply. Tracks `2~9` would need a 0 (example: `track_02.ogg`, `track_03.ogg`)

If using GOG version: Hit `Find/Replace` > in the find field enter `Track`. In replace field > enter `track_` > click preview > select apply.

6. Copy the newly named/converted tracks to your desktop

7. Copy both `DATA` and `FMV` folders to your desktop

8. PC version doesn't include loading/title screens. For loading and title screens they need to be extracted from the PSX version and converted to png. Extract the images with jPSXdec or CDMage. They will be in a 2 folders called `pix` and `pixus`

9. Create these folders in `ports\tombraider2\` in the EASYROMS partition: `audio\2`, `level\2`, `video\2`

10. Place `track_**.ogg` files and `main.sfx` (from the `DATA` folder) inside the `ports\tombraider2\audio\2` folder. 

11. Place the files inside the `DATA` folder into `ports\tombraider2\level\2`. Also copy the title and loading screen .png's inside the same directory 

12. Place the files inside the `FMV` folder into `ports\tombraider2\video\2`

13. You folders should look like this

```
ports\tombraider2\audio\2\track_**.ogg & main.sfx
ports\tombraider2\level\2\*.PNG and *.TR2 (or *.PSX if using PSX version)
ports\tombraider2\video\2\*.RPL (or *.FMV` if using PSX version)
OpenLara
```
</details>

# Tomb Raider 3
<details>
<summary>Files Needed</summary>
<br>

1. Use Steam\GOG versions (PSX is also supported but I have not tested)

2. Open where Tomb Raider 3 is installed

3. Copy `cdaudio.wad` from the `audio` folder and `main.sfx` from the `data` folder to your desktop

4.  Copy `DATA`, `FMV`, `CUTS` and `PIX` folders to your desktop

5. Loading/title screens from the `pix` folder need to be converted to .png

6. Create these folders in `ports\tombraider3\` in the EASYROMS partition: `audio\3`, `level\3`, `video\3`

7. Place `cdaudio.wad` and `main.sfx` inside the `ports\tombraider3\audio\3` folder. 

8. Place the files inside both `DATA` and `CUTS` folders insides the `ports\tombraider1\level\3`. Also copy the title and loading screen .png's inside the same directory

9. Place the files inside the `FMV` folder into `ports\tombraider3\video\3`

13. You folders should look like this

```
ports\tombraider3\audio\3\cdaudio.wad & main.sfx
ports\tombraider3\level\3\*.PNG and *.TR2 (or *.PSX if using PSX version)
ports\tombraider3\video\3\*.RPL (or *.FMV` if using PSX version)
OpenLara
```
</details>