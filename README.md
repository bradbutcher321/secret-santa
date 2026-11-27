# Family Secret Santa

A short animated show that reveals each person's Secret Santa. Everyone gets their own link;
the code after `#` holds who they are and who they drew, so nothing about the draw is stored here.

- Test run (pretend draw): https://bradbutcher321.github.io/secret-santa/#test
- Start partway in: add `&from=50` (seconds), e.g. `#test&from=50`
- New draw: `python tools/draw.py --not A,B ...` writes the send list to `../secret-santa-links.html` (outside this repo)
- Re-record voices: `python tools/voices.py` (pip install edge-tts), then bump `VO_V` in index.html
