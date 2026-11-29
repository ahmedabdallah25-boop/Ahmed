# Instagram — Islamic procrastination reels (paused 2026-11-29)

**The request:** reverse-engineer the procrastination reel at
https://www.instagram.com/reel/DgKI0LltXeX/, research life + Islam topics, then write 5 scripts.
**Where it stopped:** research is done (below). The reel itself has not been read yet, and no
scripts have been written. The user stopped the session here.

## Step 1 — get the reel (do this first)

Run **"TOOLS - Reel intake (download, transcribe, keyframes)"** (`reel-intake.yml`) with
`url=https://www.instagram.com/reel/DgKI0LltXeX/` and `language=en`. It writes
`reels/DgKI0LltXeX/{transcript.txt,meta.json,frames/}` to the `reel-intake` branch. Read it with
`git fetch origin reel-intake && git show FETCH_HEAD:reels/DgKI0LltXeX/transcript.txt`.

Run 4 (46232392743) was dispatched with both fixes below and left running at the stop. If the
`reel-intake` branch already holds `reels/DgKI0LltXeX/`, skip the dispatch.

**What doesn't work, so don't retry it:** the session sandbox can't reach instagram.com (blocked
by the proxy, for both WebFetch and yt-dlp). Nexlev's `watch_instagram_video_and_ask` is not on
the FREE plan. vidIQ's `watch_shortform_content` needs 10 credits and the account had 0.

**Bugs fixed on 2026-11-29:**
- `ls video.*` picked `video.info.json` before the mp4.
- faster-whisper's `decode_audio` breaks on the current PyAV (`metadata_errors` kwarg). It's
  bypassed now by reading the WAV with numpy.
- yt-dlp *did* download this reel logged-out. An earlier reel (DDpZc_CtXPb) got Instagram's
  "empty media response", so some reels need cookies and some don't.

## Step 2 — research (done; Quran/hadith references checked against sunnah.com and quran.com)

**What works in the genre:** "You're not lazy, you're [X]"; naming the exact scene ("it's 2am,
same three apps"); "POV: you're a procrastinator"; tiny-start rituals; "Nobody tells you..." and
"The reason you can't...". Islamic content on this topic is almost all long-form blog advice.
Nobody does the call-you-out Reel register. That's the gap.

**Top 5 angles, ranked by how likely people are to share them:**
1. **"I'll pray after this video"**
   - Hook: "You're not busy. You're letting Asr move to the end of the queue."
   - Source: Bukhari 6412, "two blessings many people lose: health and free time."
2. **The 2am scroll**
   - Hook: "You're not addicted to your phone. You're avoiding being alone with your thoughts."
   - Source: Muslim 2759, Allah stretches out His hand at night for those who sinned by day.
3. **Waiting for Ramadan**
   - Hook: "POV: it's November and you're saving your glow-up for Ramadan."
   - Source: Quran 57:16, "Has the time not come...?"
4. **"Ready" is a morning you're not promised**
   - Source: Bukhari 6416, "Be in this world as a stranger or a traveller."
   - Ibn Umar's addition: "if you reach evening, do not expect morning." Label it as his saying.
5. **Quitting Quran after three days**
   - Hook: "You don't have a discipline problem, you have a whole-juz-or-nothing problem."
   - Source: Bukhari 6464, "most beloved deed is the most regular, even if little."

**Reserve angles:**
- "I'll repent later", from Quran 63:10–11 and 23:99–100.
- "Five before five", from al-Hakim, Mustadrak 7846, graded sahih by al-Hakim and al-Dhahabi.
- Sinning and coming back, from Quran 39:53 and Tirmidhi 2499 (hasan).
- "You are nothing but a number of days", Hasan al-Basri. It's his saying, *not a hadith*.
- "Wasting time is worse than death", Ibn al-Qayyim, al-Fawa'id. Present it as a paraphrase.

**Never present these as hadith:**
- "Work for your dunya as if you'll live forever..."
- "Time is a sword"
- "Whoever's two days are the same is a loser"
- "People are asleep, when they die they wake"
- "Sleeping after Fajr blocks rizq"
- "Seek knowledge even unto China"
- "Be Rabbani not Ramadani"
- Hasan al-Basri's "beware of taswif". No chain was found; say "attributed".

## Step 3 — still to do

Break down the reel's hook, beats, runtime, words per minute, visuals and audio from the
transcript and frames. Then write 5 scripts, one per top angle, in that reel's structure.
On-screen Quran and hadith text uses Sahih International and sunnah.com wording.
