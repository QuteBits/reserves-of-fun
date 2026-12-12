# Reserves *f Fun: Wrath of the Caterpillar

![](img/poster-opera.jpg)

_TL;DR: watch the final cut: [Reserves *f Fun: Wrath of the Caterpillar](https://www.youtube.com/watch?v=ubiMyTVZzoE)_

**Reserves \*f Fun** is an AI-generated trailer for a fictional **neo action adventure** about a group of friends embarking on an exciting adventure. Or at least that's what they thought...

Genre: **NEO ACTION ADVENTURE**

Here's my journey for the FLUX: In Production hackathon. It's my second AI-generated video ever (first one being the one for AR26 half a year ago), let's see how far can I push it this time ;)

Maybe the best image describing my **layered process** and overall progress in one JPEG is showing the state of all the key moments side-by-side on various dates:

![](img/iterations-mini.jpg)

## 17.11.2026

https://www.encodeclub.com/programmes/bfl-flux-in-production

Just saw an email from Encode mentioning there will be a **FLUX: In Production** hackathon, 2 weeks of creating AI-generated shorts and movies! And who is organising it? Black Forest Labs!!! Woah, count me in! I have NO IDEA WHATSOEVER what I'm going to build but whatever it's going to be, it's going to be awesome.

## 25.11.2026

Almost forgot I registered :D Just got an email confirming the participation. Well, next Monday is the official starting day so let's see what toys they are going to bring. I can already see that there are some real studios backing it all up so the competition might be fierce. From what I see now, RTL and Nura might be my top choices for the hackathon track.

Let's wait and see...

## 30.11.2026

Well, today is the day! **140 people and counting**, 3 categories, 3k USD for the first place each. Which track should I pick? RTL is pretty open technically but has a creative restriction on characters. Nura gives almost complete creative freedom but I need to use their studio (looks super nice but I need to see if it will eat too much of my time to use it vs. creating a couple of API wrappers around BFL and just streamload image and video generation using my scripts). And Studio Babelsberg goes hardcore technical on the challenge but I'll leave that one for the pros.

After registering everywhere, I went to the BFL Studios and checked the goodies. FLUX... **FLUX 3.1 preview**, just for us? I think my eye just experienced a teardrop :D How awesome is that???

I need to get an idea what I'm going to do and what can all that tech do for me. So I went and quickly created a couple of videos using FLUX 3.0 first. The first one turned out to be pretty cool, **a guy running from a bear**:

![](img/bear.PNG)

That was pretty cool but when I extended the video to make that same guy to **escape the bear by jumping into a Roadster and riding off a cliff**, it started to become slightly comical: the character opening a door on the right side while the door on the left side opened itself, the equipment behind his back conveniently sank into the car seat, then the car unrealistically changed it position, teleported the bear 100m away from where it was, then the character suddenly got his personal driver and switched to the passenger seat and - well, that part was actually successful - drove off a cliff. Drove off a cliff and flew into the horizon in a straight line, several times bumping off "bumpy air" I suppose...

Well, that's nonsense I thought - and did a remix with 3.1 straight away. The colors were more captivating, the bear was bigger, the drive-off was simply spectacular! With 3.1 the whole thing was **much more cinematic** and entertaining. Apart from, perhaps, my character running backwards towards the bear at one point and letting it to bite off his arm. But who cares, that part could be easily edited out.

![](img/roadster.PNG)

I also saw some people being able to generate seriously cool shots. The most memorable one was probably a drunk western guy telling his young daughter (I suppose) that he is to be liked. Not gonna judge the plot but the visuals and audio sync were something that made me want to rewatch the scene several times over:

![](img/cowboy.PNG)

Here's a prompt for it:

```markdown
Cinematic 1970s American Western film scene, shot on 35mm Panavision film with warm natural grain, deep amber shadows, and dusty golden-hour light. Interior of a rustic 1870s Texas border-town upstairs room in late afternoon. 

The scene opens on a lingering medium two-shot: Lorena "Lorie" Wood, a striking young woman in a simple faded cotton dress with loose stray wisps of hair, sits near a sun-bleached wooden window, staring distantly out across the arid, empty horizon—her posture guarded and wistful, chasing a faraway dream. Thin shafts of warm evening sunlight cut through floating dust motes as a dry breeze gently lifts a worn lace curtain.

In the warm, grounded foreground, Captain Augustus "Gus" McCrae—a weathered, charismatic former Texas Ranger in his early fifties with a sun-creased face, graying mustache, sweat-stained linen shirt, suspenders, and worn leather vest—leans back comfortably in a creaking wooden chair, his battered Stetson resting on the scarred wooden table beside him. On the table sit small, tactile comforts catching the dying amber light: a heavy glass tumbler of glowing whiskey and a cool, half-full glass of creamy buttermilk. In the soft-focus background rests an iron bed with rumpled, inviting quilts.

The camera executes a slow, intimate dolly-in as Gus speaks to Lorie in a warm, unhurried Texas drawl, full of quiet tenderness and lived-in wisdom: "Lorie darlin', life in San Francisco, you see, is still just life. If you want any one thing too badly, it's likely to turn out to be a disappointment. The only healthy way to live life is to learn to like all the little everyday things, like a sip of good whiskey in the evening, a soft bed, a glass of buttermilk, or a feisty gentleman like myself."

As he speaks, Gus lifts the whiskey glass slowly, letting the amber light catch the rim, takes a savoring sip, and gestures subtly toward the simple comforts of the room. On the final line, his eyes crinkle with affectionate mischief and a roguish half-smile. Slowly, Lorie turns her gaze away from the blinding emptiness of the window back toward the warm interior; the tension in her shoulders softens, and the faintest, reluctant smile touches her lips as she meets his eyes.

Lighting & Palette: Classic Western naturalism, rich ochre, sepia, warm terracotta, and soft backlit haze, shallow depth of field.
Audio & Atmosphere: Gentle creak of wooden floorboards, faint dry wind and distant crickets outside, the quiet clink of a glass set down on timber, intimate close-miked dialogue with natural pauses.
```

I mean, look at him go, drinking whiskey with milk! Life must be tough out there...

![](img/look-at-him-go-milk.PNG)

## 01.12.2026

Today was the **Nura Showdown**. They gave us 5 super cool styles to work with and one of them is super nice:

![](img/style-mediterranean-1.PNG)

I mean, look how cool it is! Remind me of a long-lost art style of early **Broken Sword** games. Very, very charming!

![](img/style-mediterranean-2.PNG)

That's it, that cut it for me - no pirates this time, I'm going with the Nura track!

Someone also mentioned that it's possible to create scenes and **storyboards using Blender** and then "restyle" them into proper stills. That idea sounds great as you get a full artistic control over the scene creation and models are great at restyling. The only problem is it would probably take time so... I'll just trust my drawing skills on this one :)

Time to educate myself on what's possible with current AI video generation. After watching a couple of YouTube tutorials, looks like models made a huge leap in the last year or so. **FLUX 3 can do synchronised shots from multiple angles**, for example!

The **best AI-generated video in terms quality** I found was from [Dan Kieft](https://www.youtube.com/@Dankieft) in [How I Make Cinematic AI Ads with Fable 5.2 & Seedance 2.5](https://www.youtube.com/watch?v=jeMl0OSwDss). He's smart: picked the most minimalistic natural environment you could think of - which probably allowed him not to worry about a lot of things - and then did everything else super-tight! Respect Mr. Kieft, respect... Gonna follow his advice and **PERFECT CHARACTER SHEETS, LOCATIONS AND PROPS BEFORE CREATING THE ACTUAL VIDEO**.

![](img/kieft.PNG)

## 02.12.2026

Just vibing while listening to [MRJay TOKYO 4AM Mix, Vol. 5](https://www.youtube.com/watch?v=7wdjKi_ZDBg), imagining different stories and how would they play out.

![](img/mrjay5.PNG)

The more I think of it, the more my story becomes a trailer for a movie and refuses to be a contained story. Something about long-forgotten, something like a movie that makes... no, aspires.. aspires you feel alive. Something realistic, with a slight edge of danger. Several friends embarking on a journey, perhaps? But then the journey has to be unpredictable in some sense, otherwise what kind of a journey is that? Ideally, unpredictable both for the character and the viewer.

Just random thoughts but I can feel like they start to connect.

## 03.12.2026

Ok, the plot is ready! Not going to post it here until the comp is finished but here's how I converted it with `gemma3-12B` on `LMStudio` into a proper 2-minute trailer script:

```markdown
The plot and scenario for a movie trailer is the following, evaluate it, say which genre could it be and what order of scenes would you do from it for a 2-minute trailer? In chronological order:

...
```

works like a charm: one of the most creatively non-sterilized models to date, Gemma3, using a crappy laptop, successfuly converted my thoughts into **an amazing script with some strong hooks**.

## 04.12.2026

Hah, the optional mid-checkpoint has been moved from today to Sunday! That's nice. And... it's not optional anymore. Sigh...

I need some more inspiration, I feel like I'm getting somewhere. So I went and watched the latest Fincher/Tarantino collab, **The Further Mis-Adventures of Cliff Booth**. Not gonna write any opinions here except that I got what I wanted: I saw yet again **how a great OST can drive the whole movie.**

Time to generate some music for my own movie, I guess. Open **Suno**, create several tracks, profit:

- Intro (getting settled into a peaceful life. Too peaceful, perhaps)
- Spontaneous decision to go on a journey, hook (suspence, excitement)
- Journey start, the actual hook (tension, surprise)
- Action (culmination)
- Outro (cliffhanger)

using prompts like this:

```markdown
Dark ambient future garage set in a vast Chinese megapolis at night, on a skyscraper roof. Feeling of a vast, epic, fast-pace, breathtaking and dangerous adventure.

Minimalistic intro, braums. Proceed to more tension and anticipation of a dream or even utopia with dark notes of danger and lots of cinematic action, culminate with some breathtaking hard chops. In the end do an abrupt drop into a blissfull ambient.

...

Deep reese bass, some (very few) detuned guqin plucks, metallic megapolis textures, thunder sounds, FX chops and occasional chopped female vocal fragments with heavy reverb, plus breathy adlibs used as texture. Dramatic fills here and there starting from the middle, dense braums around the final part.
```

And what do you know, there's **yet another high-caliber hackathon** now running in parallel:

![](img/another-one.PNG)

But I guess there's not enough time to compete in that one, the deadline is just 4 days away from now :(

Anyways, I've been compiling **a 2-minute version of the soundtrack in Ableton** and it's 4AM already. Time to go sleep...

## 05.12.2026

Now there's a tiny problem with my script: I slowly realise that **mediterranian animation look looks too soft for my story**. Now I really like the style but it feels like I have to either stick with the story but pick a more edgy or realistic style - or stick with the style or sacrifice the story... Tarantino in me made a simple choice: "go with Koda"!

![](img/style-koda-2.PNG)
![](img/style-koda-1.PNG)

I started doing my first character renders realising how much was Kieft right: **quality of the assets matters a ton!**

![](img/char_0_main-0.png)
![](img/char_0_main-1.png)
![](img/loc_0_journey-0.png)
![](img/loc_0_journey-1.png)

Even with these assets, any videos I made were just **not as punchy as I needed them to be**. Yes, definitely picking a different style for now:

![](img/curious.png)

Koda looks nice. Perhaps too realistic but it can hold the style of my story. However, I notice that **style descriptions and props "bleed" even into the new characters**. Look at a completely new character, I didn't ask her to have any cameras. Yet she does, does she?

Anyways, let's create some more characters and character sheets...

![](img/roofer.png)
![](img/roofer-sheet-koda.png)

I tried some other styles again and it made me wish I could use the anime style. Look how much better do the character sheets look like here, no dirt, no freckles unless I need them, no thousand details I need to micromanage:

![](img/roofer-sheet-anime.png)
![](img/curious-sheet-anime.png)

Locations and props look great as well:

![](img/loc_1_journey-0.png)
![](img/smart-sheet-anime.png)
![](img/prop_1_bike-0.png)

Another thing I noticed is that **restyling in Nura lowers the quality considerably**, look at this prop being simply recolored. Not sure if it's Nura's styling prompts or the nature of FLUX models - but I guess another rule to add: **BETTER TO ONE-SHOT ASSETS TO GET HIGH QUALITY**.

![](img/prop_1_bike-1.png)

Ok, while doing all of these and getting my hands warm, I've also figured out some nice **additional symbolic details** in my story, **color finally got meaning** and I found a good working title: **"Reserves *f Fun"**.

![](img/title_draft.png)

## 06.12.2026

Time to create some soundscape: **voices and sound effects!**

**Suno seems to create a single boring voice** all the time. I opened Elevenlabs and **Elevenlabs seems to create very diverse but dry-sounding voices** for some reason. After scratching my head several times it clicked: 11labs voices give you a great range but **lack melody**. Storytelling and public speaking in general cares a whole lot about the rhythm and "melody" while you talk. And 11labs doesn't do that. So I **dropped my great voices from 11labs into Suno and... magic!** I guess that's the right way to do it. Just make sure you force Suno generate just voice (which it doesn't do reliably yet) and it will give you what you want :)

Here's a prompt for generating some interesting voices in 11labs:

```markdown
Brazilian, young adult, in his late 20s. A very deep, low crackling smoky metallic male voice. Bouncy, adventurous, very rich low frequencies, theatrical quality that's both daring and extremely calm. Speaking at a very slow, authoritative pace with occasional bursts of smirk and dramatic pauses. Studio quality.
```

Then you just create some dramatic "narrator talking crap" lyrics prompt, something like "dramatic narrator voice, no music" as style prompt - put it all into Suno and add the generated voice example as reference:

```markdown
We were frinds...
Now we're move...
Than ever before...
```

Lol, making AI generate stuff like that and listening back to it is quite funny :)

Also I need to start toying with the ideas around creating a poster:

![](img/title.png)

Ok, time to make the checkpoint entry. I guess I've figured out my workflow for this competition and I just hope I will have enough time and credits to finish it by Friday!

```markdown
Current workflow and status:

================================================================================
# 0. [100%](manual) Script - 2-minute trailer for a fictional movie
# 1. [100%](manual) Artistic direction - on top of a specific video style, what are the color palettes, symbolic props, visual metaphors etc.?
# 2. [100%](Suno) Music - OST parts shaping the atmosphere
3. [85%](manual) Storyboard - Handdrawn sketches of all the scenes
4. [20%](gemma3-12B + Nura Studios + FLUX 3.1) Characters - get all character sheet variations
    - characters are shaped but no satisfying renders or variations yet
5. [20%](gemma3-12B + Nura Studios + FLUX 3.1) Locations - get all location references
6. [10%](gemma3-12B + Nura Studios + FLUX 3.1) Props - get all prop renders and variations
    - largely done
7. [30%](gemma3-12B + ElevenLabs + Suno) Audio - Audio effects, narrator voice, character dialogue snippets
    - still need some dialogue snippets done
    - still need some environment audio snippets
8. [0%](gemma3-12B + FLUX 3.0) Videos - final renders of the scenes, just enough materials for one good edit
9. [0%](manual) Editing - Prepare the final cut
```

Overall loving it, people are posting some amazing stuff and you can feel some real passion here. Here's **some awesome fashion idea** from one of the users today:

![](img/fashion.PNG)

Today I came up with my first storyboard. Not very granular, **very broad multi-shot scenes, with one or two key shots each**. First thing I'll do is to put "landposts" here and there: key moments that the whole movie has to have. These will hold the plot together. And maybe I'm overestimating my skills a bit, because it's quite a bit of story to squeeze into 2 minutes... with what, 6-7-8 characters? Anyways, I will be doing it **layer-by-layer** as I planned, starting from a VERY RAW DRAFT and then redoing it again and again and again, each time just slightly better than the last one. Because one thing I need from it all is: **consistency**. Because what sense would it make to have one great rendered scene in the middle of 10 low-quality ones? I'd rather have 10 "good scenes" without a single great one - at least it will look **whole** and I'd be able to tell a story.

![](img/story-1.PNG)

**Less than 5 days to go**.

![](img/ok.PNG)

## 07.12.2026

**Second storyboard** done!

![](img/story-2.PNG)


all super-draft initial shots
[ ] first full storyboard and list of characters
[ ] some photos here
[ ] some assets here

## 08.12.2026

[ ] 8.12 third storyboard, all shots
![](img/story-3.PNG)
![](img/story-4.PNG)
[ ] some assets here
[ ] comment about a bear and grounding stuff (curvy bust ban on 4 vs bear graphically chopping off the arm on 2)
[ ] girls are much more difficult to reference, makes me feel like a simpleton

After 12 hours of endless directing, I managed to crash the product. Other people seem to experience something similar here and there as well:

![](img/goddamn.PNG)

It turned out to be a non-trivial issue: apparently you can't really use **visual references for video generation** :( So all you can do with all that character / location / prop creations is to generate awesome starting / ending frames for videos (because FLUX can handle it for image generation) which then could be used to create videos. And you can endlessly remix videos using text prompts but that's about it. If you need a shot where the first frame doesn't have the character in it, you're kinda doomed. Forget any character integrity inbetween scenes in this case. So what I'm doing now is I create fake scene starting scenarios where all assets are in the frame - and then **nudge the scene to set everyone into place and direct the desired action from there**.

![](img/goddamn2.PNG)

[ ] Decided to convert the original asset for John into Timmy and make him John's brother. Can't age the characters so who cares... Or can I?
[ ] 1k vs 4k first frame

![](img/wow-1k-beauty.PNG)
![](img/ok-4k.PNG)

## 09.12.2026

[ ] sleep at 6-12, wake up, slow bfl and bikes riding backweards, no competiution for me
[ ] winners of the competition!
[ ] shrinking heads idea
[ ] (take 7) "Throughout the whole shot the camera very slowly moves downwards" - Camera moves downwards sometimes generates a non-straight movement, sometimes starting it by going up...
        * some patterns like that are very hard to generate and top-down view is never top-down really unless you generate a video from scratch.

## 10.12.2026

[ ] getting more credits, im almost late

[ ] first time doing proper AI video generation (last time when I generated 8 completely independant scenes without references doesn't really count as "proper")
[ ] 1:06am, have been going for 14 hours straight (probably will hit about 70-80h commitment in total)
    399888 credits spent... Around 400 refernce shots (+assets) and 500 videos
    - **Attempt #1 (3-6.12):** 3 loc / 0 prop / 4 char / 1 scene (1 shot, 1 images, 1 videos)
        - realised the style didn't work for my ideas, changed the style
    - **Attempt #2 (6-8.12):** 1 loc / 1 prop / 9 chars / 1 scene (13 shots, 30 images, 29 videos)
        - realised what kind of key scenes I might create and got ready for a clean attempt
    - **Attempt #3 (8-11.12):** 5 loc / 7 prop / 10 chars / 7 scenes (34 shots, **386 images, 444 videos**)
        - made the first cut
        - lessons:
            - too many characters
            - too many scenes with too many characters at once
            - know the shot names, otherwise too primitive
            - learned how to hard-reset the model to give MUCH better output from references
            - love it, I want more

[ ] 03:25am full review, 55 tasks to complete it... Shiet

![](img/nice.PNG)

![](img/final-credits.PNG)