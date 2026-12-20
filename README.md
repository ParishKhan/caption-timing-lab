# Karaoke Captions subtitle test files

What survives when you import subtitles for animated captions? This collection contains eight short SRT inputs, their observed import results and a separate SRT/WebVTT export example. You can inspect the files without signing in to an editor or providing a video.

**Maker disclosure.** I’m Parish Khan, developer of [Karaoke Captions](https://karaokecaptions.com/). These are first-party tests of the app’s subtitle routines on December 20, 2026. All dialogue is fictional. No private recordings or speech recognition were involved.

## Reproduce an import

Download one SRT below, open a four-second video in the [caption editor](https://karaokecaptions.com/word-by-word-captions/) and import that file. Review the cue text and boundaries before making changes. A different timeline length changes the trimming test. The [raw results](results.json) use milliseconds for cues and seconds for individual tokens.

| Input | Observed result on a four-second timeline |
| --- | --- |
| [Four words in two seconds](word-spacing.srt) | Estimated starts at 1.0, 1.5, 2.0 and 2.5 seconds. |
| [Partial overlap](overlap.srt) | First cue ends at 2.0 instead of 2.5 seconds. |
| [Two speakers with one start](same-start.srt) | One combined line from 0.25 to 2.0 seconds. |
| [Past the end](end-of-clip.srt) | First cue trimmed to 4 seconds. Second cue skipped. |
| [Markup and line breaks](markup.srt) | Plain text “Tea & toast for two.” |
| [Reverse order](out-of-order.srt) | Earlier timestamp appears first. |
| [Japanese without spaces](unicode.srt) | The entire example is one timing unit. |
| [Accented text](accent.srt) | “Café déjà vu.” and the 125 ms start survived. |

## Does a subtitle export preserve individual word timings?

In this [two-word example](phrase.json), “Keep” ends at 0.75 seconds and “left.” starts at 1.90. Both the [SRT](phrase.srt) and [WebVTT](phrase.vtt) exports contain one cue from 0.40 to 2.90. Neither file preserves the 1.15-second internal pause as word boundaries. Keep the original timing data if you need to re-create the highlight. Use a rendered MP4 when the animation itself must travel with the file.

## Method and limits

The local test passed each string through the app’s SRT parser and import preparation routines with a duration of 4 seconds. It compared the resulting cue text and times with explicit expected values. The export test supplied a single grouped phrase directly to the two text serializers. The tests ran under Node.js 24.18.0. They cover file handling, not transcription quality, browser speed or accessibility compliance. Different editors can legitimately handle overlapping cues differently.

[Explore the timing example](https://parishkhan.github.io/caption-timing-lab/) · [Product subtitle workflow](https://karaokecaptions.com/video-to-srt/)

You may reuse the sample dialogue and fixture files in your own tests.

## Further reading

- [How to check subtitle encoding before editing](https://parishkhan.github.io/caption-timing-lab/encoding.html)
- [Why does a Japanese SRT line highlight all at once?](https://parishkhan.github.io/caption-timing-lab/language.html)
- [How can you tell whether a caption tool uploads audio?](https://parishkhan.github.io/caption-timing-lab/local-processing.html)
- [What happens when two subtitle cues overlap?](https://parishkhan.github.io/caption-timing-lab/overlap.html)
- [Will an SRT import preserve italics and line breaks?](https://parishkhan.github.io/caption-timing-lab/style-loss.html)
- [Why did the last subtitle disappear after a trim?](https://parishkhan.github.io/caption-timing-lab/trim.html)
- [Which free caption exports have no watermark?](https://parishkhan.github.io/caption-timing-lab/watermark.html)
- [Python utility for comparing SRT and WebVTT exports](https://gist.github.com/ParishKhan/f9ffe0ef4fa2bc7f3e23beb80377e596)
