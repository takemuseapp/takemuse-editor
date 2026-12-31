<a href="https://www.instagram.com/takemuse.app/"><picture><source media="(prefers-color-scheme: dark)" srcset="media/logo-dark.svg"><img src="media/logo-light.svg" alt="takemuse.app on Instagram" height="40"></picture></a>

# takeMuse.app Video Editor

**Edit your social videos with one click or one word.**

A free, open-source Claude video editor made by [takeMuse.app](https://takemuse.app). It's a video editing skill for Claude Code: it opens in your browser, and you watch Claude cut your video, one cursor at a time.

![The editor: the ums and pauses are crossed out in the text, and the video went from 26 to 12 seconds](media/dark.jpg)

You talk to the camera. You stumble, start again, say "um". Then you tell Claude:

> Edit my video take.mp4

The false starts and pauses go, captions come in, and you get a finished video next to your original. The one above went from 26 seconds to 12.

No account, no subscription, no upload. It runs on your computer, with Claude Code. It only cuts video you already have and never makes AI video.

## Try it

Put your video in a folder, open Claude Code there, and say one of these:

> Edit my video take.mp4

> Cut the pauses in take.mp4 and add yellow captions

> Show cake.mp4 below me when I talk about the bread shop

> Zoom in when I say the price, and put a title on the first three seconds

## What it does

- **Cuts by words.** Click a word, press Cut, and it's gone from the video. Click it again to bring it back.
- **Finds the mess.** One button cuts the long pauses, another cuts sentences you started twice.
- **Captions** in four styles. In the yellow one, the word being said lights up.
- **Titles and zooms** that you drag around in the timeline.
- **Split screen.** You on one half, a picture or a second video on the other. Above, below, left or right.
- **Show and explain.** A ready template: you talk, your example sits below your face as if you were holding it, and every part gets its own title. Add a card with the steps, and frames to point at things.
- **Layers.** Put a logo, a photo or a small video on top, drag it where you want it, and move it in the timeline.
- **Light, color and music**, with the loudness set for posting.
- **You and Claude in the same edit.** Change something yourself, then ask Claude for the rest. Undo works for both.
- **Light and dark.** It follows your computer, or press the moon.

![The editor in light mode](media/light.jpg)

Tell Claude "show cake.mp4 below me when I talk about the bread shop", and it lands on the right words:

![A split screen: the person above, a cake below, the captions on the line between them](media/split.jpg)

Or say "use the show and explain template with reel.mp4". Claude finds where each part begins and names it:

![The template: a card with three steps, then the example below the face with a green frame, then with a red area](media/template.jpg)

## See it on a laptop

https://github.com/user-attachments/assets/144c0f25-482e-4dbf-8ed6-4c523546c036

19 seconds, with sound. It's a recording of this editor, a little faster than real life, without the wait while the video is saved.

## Install

1. Press the green **Code** button at the top of this page, then **Download ZIP**, and open the ZIP.
2. Copy the folder `skills/edit-my-video` into the folder `.claude/skills` in your home folder.
3. Start a new chat in Claude Code and say "edit my video", with the name of the file.

**It needs** Python 3.9 or newer and [ffmpeg](https://ffmpeg.org/download.html). There are no other packages to install. If you use Homebrew on a Mac, the package is called `ffmpeg`.

### Words

To know what you said, the editor uses [whisper.cpp](https://github.com/ggml-org/whisper.cpp#quick-start), which listens on your own computer. In Homebrew it's called `whisper-cpp`.

It also needs one speech model, about 150 MB, once. Get `ggml-base.en.bin` from [the whisper.cpp model page](https://huggingface.co/ggerganov/whisper.cpp/tree/main) and put it in the folder `.cache/whisper.cpp` in your home folder.

Without the two, the editor still cuts pauses and does zooms, titles, split screen and music, but there are no captions.

### Words that move

A tilted box, big words with a pen line, a number that counts up: that's a second tool in here, and it needs two more things.

- **An ffmpeg that can draw text.** In Homebrew that one is called `ffmpeg-full`. On Linux the normal ffmpeg is enough, on Windows take a full build.
- **[numpy](https://numpy.org/install/)** for the Python you use.

## Use it without Claude

```bash
python3 ~/.claude/skills/edit-my-video/scripts/editor.py open take.mp4
```

| Key | |
|---|---|
| Space | Play or stop |
| Click or drag over words | Choose them, then cut, zoom or make a title |
| Backspace | Cut what is chosen |
| Left, right | A small step. With Shift, one second |
| Cmd or Ctrl + Z | Undo. With Shift, redo |

## Privacy

- The editor makes no connection to the internet. It starts ffmpeg, whisper.cpp and your browser, and nothing else. The page only talks to a small program on your own computer, and other websites can't reach it.
- It doesn't count or report anything.
- Claude reads the words of your video and may look at some pictures from it, because that's how it decides what to cut.
- Your original is only read. The edit is kept in a folder `take-edit` next to it, and every saved video is a new file.

## Good to know

- Tested on a Mac with ffmpeg 9. On Linux with ffmpeg 8 we tested everything except the words. It's written to work on Windows too, but we haven't tried it there. If something breaks, open an issue.
- The video above, 26 seconds in full HD, took 13 seconds to open and about 17 to save on our Mac. The longest one we tried was a little over 4 minutes, in 720p. Saving it took 39 seconds.
- Captions are tested in English. With another whisper model it should find other languages, but we haven't checked how well.
- Claude can't hear your video. Play it once before you post it.
- There is no music inside. Bring your own, and check that you may use it online.
- Do you want a tilted box, big words with a pen line, or a number that counts up? Ask Claude for "words that move". What it needs is under [Words that move](#words-that-move).

## Help

| What you see | What to do |
|---|---|
| ffmpeg is missing | Do the step under [Install](#install), then open the video again |
| No words, no captions | whisper.cpp or its model is missing. Install both, rename the `take-edit` folder, open the video again |
| The page is gone | Ask Claude to open the video again. Your edit is saved |
| Saving doesn't start | Keep the editor open in the browser, it draws the captions |

Something else? [Open an issue](https://github.com/takemuseapp/takemuse-editor/issues).

## Questions

**Can Claude edit videos?** Yes, but not in a normal chat. With this skill, Claude Code reads the words of your take, decides what to cut and makes the cuts in the editor while you watch. More in [Can Claude edit videos?](https://takemuse.app/blog/can-claude-edit-videos) on our blog.

**Is this Claude video editor free?** Yes. The code is MIT, with no account and no subscription. You need Claude Code only if you want Claude to do the editing.

**Is my video uploaded?** No. The editor runs on your computer and makes no connection to the internet. Claude reads the words of your video and may look at some pictures from it.

**What kind of video is it for?** A video of somebody talking to the camera. It's not for making a video from nothing, and not for screen recordings without speech.

**Can I use the editor without Claude?** Yes, see [Use it without Claude](#use-it-without-claude).

## License

The code is MIT: use it, change it, use it for customers. The Inter font has the SIL Open Font License, in `skills/edit-my-video/fonts/OFL.txt`. The icons are from [Lucide](https://lucide.dev), ISC License, in `skills/edit-my-video/editor/LUCIDE-LICENSE.txt`.

The takeMuse name and logo are ours and not part of the MIT license.

<a href="https://takemuse.app"><picture><source media="(prefers-color-scheme: dark)" srcset="media/logo-dark.svg"><img src="media/logo-light.svg" alt="Made by takemuse.app" height="32"></picture></a>

Made by [takeMuse.app](https://takemuse.app). Claude is made by Anthropic, and this isn't an Anthropic product.
