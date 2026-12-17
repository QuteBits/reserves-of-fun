# Reserves *f Fun: Wrath of the Caterpillar

![](img/poster-opera.jpg)

_TL;DR: watch the final cut: [Reserves *f Fun: Wrath of the Caterpillar](https://www.youtube.com/watch?v=ubiMyTVZzoE)_

- _Note: Soundtrack (4 tracks) can be found in the `./ost` folder as `.mp3` files_
- _Note: Final story, artistic direction and storyboard are at the end of this diary_
- _Note: there are also some bonus POST-HACKATHON materials I've published between 13-14.12 (the [vibe reel](https://www.youtube.com/watch?v=jUcBWoMN9q8), ["deleted scene of Dave"](https://www.youtube.com/watch?v=7vhQziafzVs) and [video visualisers](https://www.youtube.com/playlist?list=PLam7ww86P-Fc) for the OST used in the trailer)_

**Reserves \*f Fun** is an AI-generated trailer for a fictional **neo action adventure** about a group of friends embarking on an exciting adventure. Or at least that's what they thought...

Genre: **NEO ACTION ADVENTURE**

Here's my journey for the FLUX: In Production hackathon. It's my second AI-generated video ever (first one being the one for AR26 half a year ago), let's see how far can I push it this time ;)

Maybe the best image describing my **layered process** and overall progress in one JPEG is showing the state of all the key moments side-by-side on various dates:

![](img/iterations-mini.jpg)

Overall progress, day-by-day:

- Ideation
    - 30.12 Tried FLUX for the first time, generated 2 shots with a bear
    - 01.12 Watching YouTube tutorials
    - 02.12 Getting inspiration
    - 03.12 **Story: done**
    - 04.12 **Music: done**
    - 05.12 **Art direction: done** (experimented with several styles)
    - 06.12 Storyboard (v1)
- Implementation (starting from this point I was generating shots every day)
    - 07.12 Storyboard (v2), renders (v1, a couple of key scene drafts), editing (v1, aligning key scenes to music)
    - 08.12 **Storyboard: done** (v3), main character sheets (v1), renders (v2)
    - 09.12 **Character sheets: done** (v2), **props: done**, **locations: done**, editing (v2), renders (v3)
    - 10.12 Renders (v4), editing (v3)
    - 11.12 **Editing: done** (v4), "post-production" or **Renders: done** (v5, basically adding details, fixing mistakes and doing rerenders)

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

I also saw some people being able to generate seriously cool shots. The most memorable one was probably a western guy drinking whiskey and telling his young daughter (I suppose) that he is to be liked. Not gonna judge the plot but the visuals and audio sync were something that made me want to rewatch the scene several times over:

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

I mean, look at him go, whiskey with milk! Life must be tough out there...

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

As a result, I got one track that sounded like a very modern take on an opera - and it had so much drive to it that I couldn't help listening it on repeat. I guess I'll use that as a main track and **show an opera as a metaphor for the whole adventure** alongside with all the scenes! And it's so far from the normal opera that I feel it needs a different name... **neo opera**. :D

What do you know, there's **yet another high-caliber hackathon** now running in parallel:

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
![](img/title2.png)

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
8. [0%](gemma3-12B + FLUX 3.0) Renders - final renders of the scenes, just enough materials for one good edit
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

Aaand... I've made the **initial renders of all the key moments** and put them on top of the music. Rewatching it again and again to imagine what cuts will come inbetween now...

One thing is certain: I will need to think the characters and their outfits through A LOT! Their consistency will highly depend on that.

## 08.12.2026

Finished several character sheets. The level of detail I need to go through to make them recognizeable, is massive. And **woman characters seem to be much more difficult to design than man characters**: all these tiny details that matter during close ups: **earrings, bracelets, necklaces, distinct skin features, even a tiny silver chain with a pendulum on an ankle...** They play a huge role in the actual quality of the takes... Designing a male is like 1-2-3 - ready! Makes me feel like I'm a simpleton! :D

**Third revision of the storyboard complete!**

![](img/story-3.PNG)

and transfered into a digital format, from now on I can implement it scene by scene. 40 shots, is it not too many for a 2-minute feature?

![](img/story-4.PNG)

**One thing I don't like about FLUX is the grounding levels.** It's like ok, I'm not creating any bad or unsafe content here - but come on, why trying to define a non-neutral bust size for a character sheet ("she has a larger curvy bust size") gets my render banned - but generating a grizzly bear chopping a man's arm off in a very graphical way is ok??? How am I supposed to describe a woman body in a non-bannable way? I can't omit these details after all (unless I wanted to create average similarly looking characters).

After 12 hours of endless directing, I managed to crash the product. Other people seem to experience something similar here and there as well:

![](img/goddamn.PNG)

It turned out to be a non-trivial issue: apparently you can't really use **visual references for video generation** :( So all you can do with all that character / location / prop creations is to generate awesome starting / ending frames for videos (because FLUX can handle it for image generation) which then could be used to create videos. And you can endlessly remix videos using text prompts but that's about it. If you need a shot where the first frame doesn't have the character in it, you're kinda doomed. Forget any character integrity inbetween scenes in this case. So what I'm doing now is I create fake scene starting scenarios where all assets are in the frame - and then **nudge the scene to set everyone into place and direct the desired action from there**.

![](img/goddamn2.PNG)

Now, the problem I currently have is that none of the characters given as original assets, make sense for my story. They are all too young (teenagers) and the only adult person is like their dad or something... So I **decided to convert one of the original characters into an older version of themselves** or just create **an older brother**

**Aging characters in the same scene turned out to be brutally hard**. FLUX just puts both characters into the scene and there's not much I can do about it :( Or can I? Here's a trick that worked: **put both versions of the character into the reference image** and then when generating the video, **ask one of them to escape the scene and then appear in the place of the other character** doing something.

Another issue: turns out generating **1K reference images creates REALLY malformed characters**:

![](img/wow-1k-beauty.PNG)

So I need to create a **4K** version if I want them to look properly in the scene:

![](img/ok-4k.PNG)

So much better.

## 09.12.2026

Think, generate, edit, sleep, repeat... I've completely messed up my sleeping cycle: went to sleep at 6am and even then my brain wanted to continue, I even felt like going to sleep is the last thing I actually want to do in the moment. Anyways, I need a good sleep or I won't be able to produce with a fresh head later.

Woke up at 12 and remembered about the side-competition happening. And the deadline is today. Well, I could use one of my scenes to create a vibe video around it: a night drive on MX bikes: just put one short cut as reference and then ask FLUX to extend it again and again and again and again...

Also I need to complete creating my character sheets, otherwise I can't even make the first complete edit...

Sounded like a cool plan and a much needed small distraction but the reality was different: with all the new FLUX 3.1 release announcements, the **BFL Studios** was sooooo slow. And clicking through the videos took so much time that I abandoned this idea after 3 hours of going 100% on doing this vibe video. Also I got tired of getting shots where bikes move backwards, people sitting backwards on the bikes, having 3 legs - or even arranging people on the bikes would be often wrong, me wasting the precious credits I got :/

Ok, let's switch to generate the character sheets.

![](img/finally-all.PNG)

I had such a blast with the characters! Here's the main character, who does not anything amazing about him but that's exactly how one could show him growing throught the movie:

![](img/John.png)

Here're some of his friends: the "spark of the company" that convinces them to go on a journey, "the Muscle" (with a silly starfish tattoo on his neck) and "the Beauty":

![](img/Lin_holiday.png)
![](img/Nate.png)
![](img/Joline.png)

And of course, my favorite, **Dave**. Dave is the most chill person on earth, wearing the same tshirt of his favorite band at all occasions, no matter if he meets friends or travels to China to sit in a fancy opera:

![](img/Dave.png)

Or here's one that has itself as an ingredient (I hoped it would help the video generation to keep the scar more consistently):

![](img/eait-it.PNG)

Anyways, the main crew is ready!!! Time to make some takes now.

![](img/The%20Crew.png)

After a while, my takes finally start to take some nice shape. My opera shots now look proper: truly beautiful outfit, a chair deserving the performance - and all the smokes and lazers around it :D

Another thing I've noticed both in creating character variants from references or redoing an image in several steps, from the original image: **FLUX seems to slowly shrink character heads and converge their facial features to some kind of a face archetype**. Doing Omni references to the scenes did the same **not only with the characters but with the overall style and mood of the scene**. Looks like **AI shrinks pretty much everything if you use it sequentially on the same asset.

Also if I name my characters something like "Nate - Business", referencing them would sometimes just put a suit on them in the video! :D I guess that has more to do with Nura Studios and how they embed the references? Or is it FLUX feature?

One other bit I noticed was this: asking the camera to go in a straight line ("... Throughout the whole shot the camera very slowly moves downwards in a straight line ...") still creates a non-straight movement, sometimes even in an opposite direction from what I've asked for. The **hardest angle to generate is still the "drone footage top-down view angle"**. I managed to get 3-4 seconds of it from random shots though, just asking it to do several camera angles from above.

While doing props, I understood why "model sheet" is still in Experimental mode. Here's a model sheet for a set of pants, shoes and a bandana (outfit for the Shinobi group in the movie). WHY DOES IT KEEPS ADDING A BULLETPROOF VEST???

![](img/lol-vest.PNG)

Otherwise LOTS of fun with the props:

![](img/Real%20Bike.png)
![](img/Caterpila.png)

And of course everything we need for a great **neo opera** ;)

![](img/Opera.png)
![](img/Opera%20chair.png)
![](img/tradition.png)

And even a potential remix of a character closeup for an OST cover:

![](img/ost_cover.png)

Finishing the day with the first **complete edit**. Now what's left is just redoing EVERY SINGLE SCENE to add all the details (lens flare effects for the sun, lasers shining through the smoke in the opera shots, tiny weather details in the chase scene, lighting and specific scars for the S character etc.)

## 10.12.2026

Time is getting tight... And I desperately need more credits. I've burned through 220000 from 300000 ones given originally and I already see that in 6-8 hours I will be done. **Need to ask for some help urgently**. If I'm correct, I need about 200k more.

I got 50k. And a promise to get me another 100k. That's amazing but I feel like I need to be a bit more careful with generating new takes, it will be close.

Ok, let's start generating all the scenes with proper references now!

I've discovered probably **the most useful trick** that increases the quality of video cuts dramatically: if you use a reference image, often the video will be super stiff or lack quality in any sense of the word. But **if you start the prompt with something like "Very quickly: shut down the scene and all the light sources and then switch it back on", it starts to look like magic. Here's an example without that trick and one random sample with the trick, where you could see a HUGE difference in quality:

![](img/without.PNG)
![](img/with.PNG)

And I had to do that **A LOT**. Basically FLUX 3.0 feels like a model that you can ask to render 4-5 details and not more (otherwise iit just collapses completely and the cuts start resembling some primitive computer strategy game with very bad graphics) - and before it even starts, you have to artifically force it to have something similar to an electric shock or a heart attack, otherwise its outputs look very weak. And you can't really use the Omni reference retouche much because with each remix it will destroy the original reference / art direction a bit. But if you get to the point where you one-shot a take properly, it does magic!

## 11.12.2026

It's 1:06am and I have been going for 14 hours straight (probably will hit about 70-80h commitment in total)... I'm so exhausted but I have to move on. I've burned through almost all the credits and I still need about 50 rerenders...

Statistics so far:
```markdown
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
```

03:25am full review, finished my **full review of all the takes in the final edit**: 55 things to fix... Shiet... But I won't give up, I can make it! Here's how my edit / scenario looked like in the end:

![](img/scenario.PNG)

It's 9pm, I'm doing the absolute last edits with just 3096 credits left and... Nura shutdown the credit usage. NOOOOOOOOOO! Anyways, I'm ok :)

![](img/nura-what.PNG)

About 80 hours, 500 video takes and 1000 images later... it's done! So exhausted. And happy :)

![](img/nice.PNG)

If you got here, here's a gift for you: the actual story, artistic direction and the storyboard I created when doing it:

```markdown
## Plot

3 guys and 2 girls have been friends for a very long time, they are in their late 20s, all single, slowly settling down for a very calm and chill life somewhere peaceful. But a peaceful life might also be a life where nothing ever happens to you and they start feeling it. It's shown through the lense of the main character, John.

At the same time there is a viral phenomenon, the group called Shinobi that does absolutely insane dangerous tricks (some absolutely novel extreme sport akin to parkour and base jumping - but novel). And nobody knows who they are or where they live.

One day the four friends gather together as usual the girl (Lin) is late. She runs inside and tells the guys that she might have figured out how to find Shinobi group. They all just make a decision to go for a trip, anticipating a short and inspiring adventure.

They land in China in one of the megapolises and start looking for the group. The more they look, the more slightly strange things start to happen but it doesn't stop them. If anything, they all start getting more and more excited and brave in exploring the city and its communities, getting into more and more exotic and dangerous places. One of them starts feeling uneasy, something is not right. Then he disappears and the group thinks that he bailed out. Suddenly they find him and he... blind. And he just says to the group to run, run away while they can.

Then in a very quick series of events the group starts escaping that place and a gargantuan amount of action happens to them: many strange people running after them in the city, the group escaping on dirt bikes from an absolutely gigantic truck following them and crashing evertything on its way, the girl somehow ended up in a situation where she needs to jump off a skyscraper. And so on and so on.

They manage to escape but barely. Some adventures have a point of no return and they have probably reached it and turned back. Very happy to be alive and not being able to look at the world the same way as before.

## Art direction

- Title: bright yellow (color of danger) with * (in "*f", instead of "of") being a light bulb with a yellow butterfly flying around it
- First half: static, symmetric, yellow'ish tones, desaturated palettes, solitude, day and sunshine all the way
- Reach the point of no return
- Second half: vivid, asymmetric, chaotic, moving, organic, speck in the universe, mostly at night
- Start with the Sun (in the West), end with a Blood Moon (in the East)

## Scenes (39 shots)

### Scene 1: Boredom
Music: monotone drone / ambient track

00:00-00:03 Burning sun in the middle of the screen, cloudless sky, sounds of heat, summer, several tiny butterflies flying around
00:03-00:07 Top-down drone footage of a perfect clean biotech or university sector, lots of white, green, straight lines, people walking, slow camera rotating
    Narrator: "We built ourselves a good life..."
00:07-00:10 [@john] exits his shift and says goodbye to the [@clerk]. Clean building, almost sterile
00:10-00:11 [@john] at home, getting himself milk from the fridge
00:11-00:12 [@john] in the living room watching TV
    Narrator: "Safe..."
00:12-00:14 [@john] in the living room, after eating his food, assembling a rubick's cube. The shot is from the front, showing him age by a couple of years
00:14-00:15 closeup on the rubick's cube final move, it being assembled with each face having same colors
00:15-00:20 [@john] is completely devastated by the emptiness of his existense and slowly puts the cube down
    Narrator: "Perhaps, too safe..."

### Scene 2: Hook / trigger
Music: uplifting beat

00:20-00:22 [@john], [@joline], [@nate], [@el] are sitting in a cafe and [@lin] appears
    [@lin]: "Guys, have you seen this?"
00:22-00:25 [@lin] shows a social media video on her smartphone where 4-5 [@shinobee] are performing some parkour, jumping from building roof to another
    [@lin]: "Shinobi has released a new video"
00:25-00:27 [@john], [@joline], [@nate], [@el] look at eachother as if asking eachother "are you thinking what I'm thinking?"
    [@lin]: "I think I know how to find them. So..."
00:27-00:30 Shot of flight tickets in a hand
    Narrator: "So we made our first step into the unknown..."

### Scene 3: Embarking on a journey
Music: [@xiuxiu] doing an intro for her performance

00:30-00:32 A shot of a hand covered in intricate traditional chinese clothes
00:32-00:39 [@john], [@joline], [@nate], [@el], [@lin] turn up in China, observing the vastness of a megapolis
00:39-00:40 The same hand in chinese clothes does a pluck on a guqin
00:40-00:43 [@nate] face closeup, his widened eyes looking at the city and him slowly saying "FAAAAA...", realising what they're getting themselves into

### Scene 4: Extatic
Music: [@xiuxiu] starting the main part of her performance

00:43-00:46 Turnaround shot of [@john], [@joline], [@nate], [@el], [@lin] soaking in whatever they see in the middle of Shanghai. Overwhelming euphoria.
00:46-00:49 A beautifully dressed woman opens a door into the opera where every performer wears very traditional clothes. The scene is prepared for someone important to perform (it's going to be [@xiuxiu])
00:49-00:52 [@lin] shows up in the sky, showing several silouettes moving fast across the roofs. It's the first time they spotted the Shinobi team
    [@lin]: "Look! Look!"
00:52-00:55 starting a [@bike]

-> fit buying and starting the motorcycle scene here somehow?

### Scene 5: Reaching a point of no return
Music: [@xiuxiu] performing an insanely difficult opera part, intensifying more and more

00:55-00:57 Frontal dramatic shot of [@xiuxiu], a unique opera singer, starting to sing, very rapid stoccato
    Narrator: "But the deeper we went..."
00:57-00:59 [@el] on the street, feeling that someone is watching him, turns around and the figure (one of the [@shinobee]) quickly disappears behind a corner
00:59-01:01 [@joline] staying in the crowd and someone suddenly taps her on the back, she quickly looks around but there's nobody there...
01:01-01:04 Frontal closeup of [@xiuxiu] intesifying her stoccato
    Narrator: "The stranger it got..."
01:04-01:06 Sudden appearance of [@scar], saying to [@nate] and [@joline] that they have to turn back while they can
    [@scar]: "Turn back while you can..."
01:06-01:08 [@hand] drawing a line in the sand in front of [@john], [@joline], [@nate] and [@el]
01:08-01:11 [@twins] appear in front of a lonely [@el]
01:11-01:13 [@john], [@joline], [@nate], [@lin] open some door with a screetch discovering [@el] in bad clothes on a dirty mattress, on his knees...
01:13-01:18 [@el] slowly raises his head with eyes closed. He opens them and you can see that he's blind (shock moment). Then he shouts "RUN!"
    [@el]: "RUN!!!"

### Scene 6: Culmination
Music: [@xiuxiu] culmination of her performance, very very highly pitched notes

01:20-01:22 [@john], [@joline], [@nate] and [@lin] escaping some warehouse and hundreds of [@shinobee] are pursuing them, sprawling from every hole possible
01:22-01:27 [@scar] saving an unconscious [@lin]: she grabs her and breaks through the window, jumping off several hundred meters from a skyscraper, wearing a parachute. It all happens in the night, allowing to show amazing views of Shanghai at night, from a high attitude.
01:27-01:28 [@john] kissing [@joline] against the wall in a forsaken hospital - the tiniest moment for romance in the middle of chaos around them
01:28-01:30 [@scar] and [@lin] jumping into a swimming pool to hide under water from something
01:30-01:34 [@john], [@joline], [@nate] and [@lin] escaping from a huge yellow Catterpillar truck (driven by [@shinobee]) on 2 dirt bikes, driving on a wrong lane in the city, trying to outpace the truck that causes tremendous mayhem while chasing them
01:34-01:39 Top-down footage, absolute chaotic movements with all the [@john], [@joline], [@nate] and [@lin] escaping from the Catterpillar and hundreds of [@shinobee] closing in on them
01:39-01:42 [@joline] escapes through a corridor of a forsaken hospital, opens the door and... something kicks her unconscious
01:42-01:47 [@joline] eyes closing and tear flying out of it into the viewer...
    Narrator: "Just breathe..."

### Scene 7: Just breathe
Music: very chill nostalgic downtempo music

01:47-01:58 [@joline] opens her eyes and discovers herself in the back of an off-road truck with [@john], [@nate] and [@lin] and two [@bike]. They are slowly driving towards the night city and the camera slowly shifts towards the night sky with the blood moon right in the middle of it.Title appears on top of it, with "*f" covering the moon and a yellow butterfly flying towards it
01:58-02:00 Fade out

### Deleted Scene: Night Drive

The plot and scenario for a movie trailer is the following. Study it and help me to come up with one long (60s) "deleted scene" where they all chill and drive on three Huskwarna dirt bikes around a sundown / blood moon Shanghai for the whole minute, on top of a great nostalgic up-tempo beat. No words, just scenes after scenes of great views and small glimpses where you can see they are friends and it evokes some feelings in the viewer like "I wish I'd be one of them". Very visual, mesmerizing, continuous movement somewhere without a goal or a purpose - and they don't need either... Something that would be great to watch after the action-packed trailer.
```

![](img/final-credits.PNG)

## 12.12.2026

Created a small vibe video for one of the soundtrack songs, I think I should do that for all of them. Or at least **release the soundtrack** on YouTube or something.

<!-- ![](img/nightdrive.PNG) -->
<!-- ![](img/nightdrive-2.PNG) -->

## 13.12.2026

Completed and published the "B-Sides pack":

- the [whole soundtrack](https://www.youtube.com/playlist?list=PLam7ww86P-Fc) with slightly moving background as a cover. I really like it :)

![](img/ost.PNG)

- and a [vibe reel](https://www.youtube.com/watch?v=jUcBWoMN9q8) on the credits track

![](img/nightdrive-3.PNG)
![](img/nightdrive-4.PNG)

- and a [deleted scene of Dave](https://www.youtube.com/watch?v=7vhQziafzVs) which was super fun to create :D

![](img/dave-scene.PNG)

## 16.12.2026

Finals ceremony! Didn't win anything but learned a lot from simply watching what did all the other contestants come up with (and props to all the winners, well deserved).

Anyways, I've also noticed that today is the last day for the **500000$ Prompt Battle** competition at Higgsfield and it's about creating prompts that "break" AI in some ways ;) Sounds like a lot of fun, going to try to submit something there as well...

![](img/not-very-safe.PNG)

THE END.