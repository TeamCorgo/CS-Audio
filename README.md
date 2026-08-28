<p align="center">
  <img src="./images/web_header.gif" alt="MissionForce: CyberStorm Logo">
</p>

# Audio

## Music
Progress: 🟩🟩🟩🟩🟩⬜⬜⬜⬜⬜ 50%

Loose `.ogg` files can be found in the install directory. Cyberstorm allowed players to 'stream' the [Red Book](https://en.wikipedia.org/wiki/Compact_Disc_Digital_Audio) music from the game CD to avoid useing hard drive space (1996 woes). The `.ogg` files should be the same songs as the Red Book audio however the Red Book audio should be higher quality as the provided `.ogg` may have been quality reduced for 1996 resource constraints.

Next step: Extract the Red Book audio direct from disk (Cannot be done from GOG version).

## SFX
Progress: 🟩🟩🟩🟩🟩🟩🟩🟩🟩🟩 100%

Process: The `.rbx` have been examined / dumped produceing a collection of `.wax` files. 439 raw `.wax` files are preserved along with modern [converted](https://github.com/juanitogan/rbxit/blob/master/tools/wax2wav.py) `.wav` files. 

Next step: The files uploaded kept their `DIGI_###.wav` format seen within the `.rbx` files. It would be easier to work with the audio files if they were named based on their content. Consider the possibility that currently unknown file extensions may also contain SFX information.
