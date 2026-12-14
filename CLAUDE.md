# ICM & Anaesthesia Digest: notes for the weekly run

These override the generic steps in the scheduled prompt where they differ.

## Research
- Network access was opened on 7 Oct 2026. Fetch with curl and a browser User-Agent. criticalcarereviews.com and 39essex.com still return 403 (site bot protection), so read both from Gmail. Omar subscribed on 7 Dec 2026 to the 39 Essex Mental Capacity Report by email and to CCR's "Paper of the Day" emails. Search Gmail for `"Mental Capacity Report"` and `from:criticalcarereviews.com "Paper of the Day"` (CCR Paper of the Day comes from rob@criticalcarereviews.com, subject "Critical Care Reviews Paper of the Day", seen 7 Dec 2026; the 39 Essex sender is not yet confirmed. As of 14 Dec 2026 the only 39 Essex email was "Please verify your email address" from marketing@39essex.com, sent 7 Dec, so the subscription may be unconfirmed; also search `from:39essex.com`). Use any CCR critique text in those emails as the CCR critique. Fall back to WebSearch for 39 Essex only if no email has arrived.
- Read these feeds every week (verified 7 Oct 2026) and keep items first published in the window:
  - Journals: Anaesthesia https://associationofanaesthetists-publications.onlinelibrary.wiley.com/feed/13652044/most-recent · BJA https://www.bjanaesthesia.org/current.rss · JAMA https://jamanetwork.com/rss/site_3/67.xml · NEJM https://www.nejm.org/action/showFeed?jc=nejm&type=etoc&feed=rss · Lancet Respir Med https://www.thelancet.com/rssfeed/lanres_online.xml
  - Safety: MHRA alerts https://www.gov.uk/drug-device-alerts.atom · Drug Safety Update https://www.gov.uk/drug-safety-update.atom
  - Medicolegal: PFD reports https://www.judiciary.uk/feed/?post_type=pfd · EWCOP https://caselaw.nationalarchives.gov.uk/atom.xml?court=ewcop · MCLP https://www.mentalcapacitylawandpolicy.org.uk/feed/
  - Discourse: The Bottom Line https://www.thebottomline.org.uk/feed/ · St Emlyn's https://www.stemlynsblog.org/feed/
  - No working feed found yet for ICM (Springer), Critical Care (BMC), AJRCCM, HSSIB, RCoA or PulmCCM. Use their journal pages or PubMed (now reachable), and update this list when a feed URL is confirmed.
- Read the newest Critical Care Reviews subscriber newsletter from Omar's Gmail first (`from:rob@criticalcarereviews.com subject:Newsletter`). It arrives on Saturday or Sunday night and is the lead source. Its "Quick Takes" give CCR's own numbers. When a figure comes from CCR's summary rather than the paper, attribute it naturally on air ("CCR's critique reports…"), as you would any source.
- Use WebSearch to corroborate details such as DOIs, trial design and court case pages. Never use an unconfirmed number.
- Also search Gmail for the past 8 days for journal alerts, MHRA/Drug Safety Update, Mental Capacity Report, PFD, The Bottom Line and FOAMed newsletters. Omar may subscribe to more over time.
- Open primary sources (papers, judgments, PFD reports) directly and quote from them rather than from summaries.

## Getting full texts (Omar, 7 Dec 2026)
Publisher sites (Lancet, JAMA, Elsevier, Wiley, LWW) return 403 to the sandbox, and the sandbox can't use Omar's NHS login. Before treating a paper as abstract-only, try these routes in order:
- PubMed Central: open-access full text through E-utilities (`efetch.fcgi?db=pmc`), found via the PMCID in the PubMed record.
- ClinicalTrials.gov: protocol and statistical analysis plan PDFs (`cdn.clinicaltrials.gov/large-docs/...`) and the API (`clinicaltrials.gov/api/v2/studies/NCT...`). This gives power calculations, outcome changes and design details. It worked well for FISSH on 30 Nov 2026.
- The web-fetch agent, which sometimes gets through where curl is blocked.
- Author repositories and preprints. Label any preprint as a preprint.
- FICM, RCoA, criticalcarereviews.com and 39essex.com block automated fetches. Use Gmail (newsletters and Paper of the Day) for these. Omar declined saving PDFs to Drive (7 Dec 2026), so don't ask him to.

## On air: no talk about access (Omar, 7 Dec 2026)
- Omar doesn't want to hear that the hosts couldn't read things. Never say on air that a paper, editorial or page was paywalled, blocked, couldn't be opened or wasn't read. This overrides the scheduled prompt's "report blocked sources as unchecked" for the audio. That rule now applies only to the show notes.
- Discuss only what was actually verified, and attribute it to its source in the ordinary way ("the paper reports…", "the editorial argues…", "CCR's critique notes…"). If you couldn't read something, leave it out of the script entirely: don't mention an editorial you haven't read. Don't imply you read more than you did.
- If an item can only be covered thinly, give it less airtime or drop it. Never fill gaps with hedging or guesses.
- Keep the "Unchecked this week" line at the end of the show notes, as one short line.

## Core knowledge and CPD (Omar, 7 Dec 2026)
- Omar wants the podcast to build general ICU knowledge as well as keep him current. The deep-dive strand follows the ICM curriculum. See `curriculum/SYLLABUS.md` for the key capabilities, what's already published, the gaps, and the queue.
- Each week, after the weekly episode is published, make two deep dives from the top of that queue, following `drafts/BRIEF.md`. Publish each as its own feed item titled "Deep dive: <topic>". Then update `curriculum/SYLLABUS.md`. Omar's own topic requests come first. If the run is short of time or Gemini quota, one deep dive is fine; say so in the email.
- Linking news to the core material: when a weekly news item touches a published deep dive, say so on air in a sentence ("this sits on top of what we said in the fluids deep dive…"). Say whether it changes that deep dive's message. If it does, add "Update: <topic>" near the top of the syllabus queue.
- Don't add a recall or quiz slot (Omar declined it, 7 Dec 2026).
- CPD: end every episode's and every deep dive's show notes with a short CPD block: listening time, three learning points, and two reflection prompts.

## Discourse around each item
- For each major item, look for what clinicians are saying, not just what the paper found. Check the journal's own editorial and correspondence, CCR's critique, The Bottom Line, St Emlyn's, EMCrit, PulmCCM, REBEL EM, ICM-focused podcasts, and public posts by named clinicians and triallists (use WebSearch with site: filters where fetch is blocked).
- On air, attribute it ("the accompanying editorial argues…", "on The Bottom Line, they point out…"). Keep opinion clearly separate from the evidence. Never invent a quote or attribute a view to a named person unless you've seen it in their own words. If you can't find any discourse, say nothing rather than imply there is consensus.

## Audio
- Render with `python3 tools/render.py script.txt <out.mp3> "<D Month YYYY>"`.
- Use only `gemini-3.8-flash-tts`, with Kate as Kore and Tom as Charon. Never switch models partway through an episode: the accents change, and Omar finds that distracting. The script exits non-zero rather than mixing models.
- Each Gemini call re-samples the voices, so accents can shift at every segment join. render.py uses about 9,000-character segments: a 10-minute deep dive is one call and a weekly episode four or five. Don't shrink SEGMENT_CHARS, and don't set a low temperature (it makes the model babble). A seed is accepted but doesn't make the voices repeatable.
- Gemini returns a WAV with a C2PA chunk after the audio, not bare PCM. render.py keeps only the WAV data chunk; treating the whole payload as PCM put a burst of white noise at every join (fixed 8 Oct 2026).
- The Gemini key is meant to be on a paid tier. If you get 429 quota errors that mention the free tier, billing has lapsed. Re-run later (finished segments are cached), or fall back to Kokoro for the whole episode and say so in the email.

## Length and depth (Omar, 7 Oct 2026)
- Omar prefers longer, more in-depth episodes. This overrides the scheduled prompt's 4,000-4,500 words and 30-minute cap.
- On a full week, aim for about 5,500-7,000 words (roughly 35-45 minutes). Hard cap: 50 minutes.
- Spend the extra time on depth, not more items. Go further into methods, the trial's place in prior evidence, discourse and disagreement, and practical implications. A quiet week is still shorter: never pad.

## Publishing (Omar, 7 Oct 2026)
- Always add episodes; never replace or overwrite one that's already in the feed. Don't edit an existing `<item>` or overwrite its MP3.
- No feed cap (Omar, 12 Oct 2026): keep every episode. Never remove items or MP3s. This overrides "Keep at most 12 items" and the earlier 40-item cap in the scheduled prompts. Items are listed newest first.
- If there's already an episode for today's date (a re-run, an extended edition, or a correction), publish the new one alongside it. Use `episodes/YYYY-MM-DD-2.mp3` (then -3 and so on), a matching guid such as `od-digest-YYYY-MM-DD-2`, and a title that says how it differs ("extended", "correction" and so on).
