The original game (vanilla) uses a pretty weirdly way to play the animated intro cinematic in order to save memory space, that times they had to save every bite to fit the desired floppy size. Thus, both xcom1 and xcom2 used a very unhandy way to compress intro files, and OXC had to inherit it to be able to read original files properly. I can imagine how hard it was to reverse engineer that process, but both ways of compressing files are not what I would like to do to make my own cutscenes. If you are interested in details of that compressing, check OXC forums [here](https://openxcom.org/forum/index.php/topic,7776.msg124654.html#msg124654), but I would like to use FLC player directly without that additional processing (I'm sure my players would forgive increasing mod size for a few Mb to get custom animated intro cinematic). To do that, thanks to Drosan, we have a new bool property, that would say the game to ignore the confusing vanilla process. The resulting snippet to replace vanilla intro would look like this:
```
cutscenes:
  - delete: intro
  - type: intro
    useUfoAudioSequence: false
    customCutscene: true #this new property would set up simple player option
    audioTracks:
      - MY_AUDIO
    videos:
      - Resources/Slides/intro.flc
```
This feature **does not** require `ftaGame: true` in order to be enabled.