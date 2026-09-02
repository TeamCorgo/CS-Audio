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

Four hundred thirty-nine files have been processed. Game music is smeared across multiple formats `red book audio`, standalone `.ogg` and mixed in with SFX as `.wax`.
A document [Audio Manifest](./sfx/audio%20manifest.xlsx) is used to track the file's name and its content in an intellegent mannor.

Next step: Review [Audio Manifest](./sfx/audio%20manifest.xlsx) for missing entries and update the manifest.

## Tools
`.wax` files were converted useing [SoX](https://sourceforge.net/projects/sox/) into `.wav` files. **SoX** cannot convert the file directly and needs addtional context fed into the conversion process. The application [wax2wav.py](https://github.com/juanitogan/rbxit/blob/master/tools/wax2wav.py) is used to supply **SoX** with everything needed for the conversion.

