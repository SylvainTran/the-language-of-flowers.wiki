## Process Journal :writing_hand:

Where I put my thoughts on Games as Research. :lab_coat:

Estimated Time To Read: :woman_shrugging:

<hr>

### May 2022
- Links here.
### June 2022
- Links here.
### July 2022
- Links here.

<hr>

### May 9th, 2022. 11:25 PM.

# Sylvain put emotes everywhere now, and thinks it's cool. 😭

I'm putting emotes everywhere after re-reading my previous project repository. My apologies to 🌍. 
Nobody READS that much. Hopefully these tiny little icons bring some joy to your day.

- _Today_

I made a list over the past few days of what I kind of feel confident about using, technically speaking (at an elementary level, of course), in the project(s). I'll post up about this later, if I can find a way to be more concise.

### May 10th, 2022. 8:24 AM.

# Sylvain dumped a few core ideas into the [Idea bin page](https://github.com/SylvainTran/speculative-futures-project-2/wiki/Idea-bin) 💡.

### May 13th, 2022, 2:50 PM.

After discussing our week's progress, I settled on making a "CBT Game". Remains to understand the narrative structure and finer details of materializing the game, for which I should already plan and do prototypes on paper for next week. I know there are clear problems in the design already and I need to analyze both my own "requirements" or goals and perhaps look for certain references. Pippin let me know about "Why Not Games"'s own version of Tower Defence in conjunction with cognition (Note: my approach is not the same. I want to emphasize experience, story and social relationships - both with the self and others). I will also import the project's previous prototype into the repository this weekend and work on things.

# Sylvain's looking into why he's doing this CBT game.

I think that there are a lot of people who struggle to understand, cope, or work with their thoughts, behaviours and feelings out there. As university people (but this may concern some of us as well), we're pretty well adjusted so this may look like "common sense". But in this framework, I assume that this is not the case for most people in reality. Specifically, I anticipate that mental health needs for society will only grow, and will take more space in the air then presently when thinking about health in general (physical vs. mental health fusion in a sci-fi? LOVE the psychological therapist on board on the Mass Effect 2 ship, sending you emails about the crew's mental health. Might look into that again.), but a larger, profitable (and materialized) industry. So here's the real question: where does Psychological therapy begin and where does Materiality end? What would a futuristic therapy look like (onboard a spaceship on the long voyage? on a colony? on earth?), considering methods like CBT today, and how would it be marketed or documented by futuristic creative agencies or big corporations?

### May 16th, 2022, 11:32 PM.

After reflecting about Pippin's pragmatic approach to artistic expression/work, I decided to do somewhat the same and focus on outputting using _what I could_ at the moment. What is it that I can do, need to do, and want to do at the moment/in the next two-and-a-half months or so? This led to merging my ongoing work learning Unity more deeply (going for the professional certification this summer!) as well as my work struggling to keep up with frontend frameworks like React.js and Bulma, etc. for a Co-op internship in the Fall. Because I'm working on my portfolio website as well, the idea naturally occurred in parallel (I had also generated a few dozen ideas on how to use JQuery, HTML, CSS and React.js to express meaning in tandem with smaller games in a README for the WebCompanion folder) to re-use/re-contextualize my portfolio website's structural layouts/elements, a frontend project that I needed to do (an E-learning system), and somehow, my Unity tower defence CBT prototype. All of these ideas weren't mutually exclusive, given how Unity exports to WebGL, which means it can function the same as Three.js, A-Frame or Phaser.js. Since I know Unity more than these, and given that Unity is superior in editing and building capacity etc., it was fairly straightforward to decide to go ahead and do a paper prototype, then attempted a higher fidelity prototype with just the React.js structure for HTML/CSS in my E-learning system. Looking at the Unity API for browser communication, it all seems completely possible to communicate between Unity and the DOM, in both directions, and desirable to try doing so. Encouraged by the thought, I quickly put together (by re-using past React.js components in my own library) a sketch of the general idea/interface which only has the base structure but is very telling nonetheless. I found it a lot of fun generating random narrative moments that used the same HTML structure as my portfolio, almost exactly, but in a video game diegetic capacity. This led to three or four sample experiences without their image or teaser clip (again re-using a portfolio gallery structure) and without the actual "play" button for each of these mini-experiences yet.

But the last thing I wanted to try and rapidly prototype first was to capture a few in-game experiences' screenshots and clips, and put them into the website before any "play" function exists... At this point, the "requirements" seem to be clearer and I have more confidence in the general idea of the project. Remains to "execute it well and keep it coherent and simple" at every step. Also, a risk evaluation would be nice: I identified a few targets to assess:

- The mini-games/moments I currently assume are rapid to generate in Blender/Substance Painter/Maya/3DsMax following the generation of a random (poetic?) narrative brief. This confidence is gained by my generating a lot of 3D models recently at night to keep up with my level design/art interests this summer. I'm also decent at 3D kitbashing in general. I assume that these mini-scenes, quickly populated by sketching 3D modular assets using modern or sci-fi references, do not have to be interactive (e.g., only the hero pictures, and an in-game clip) or if so, very slightly only?

- The ease and scalability of the idea: currently it's about the same weight as implementing an actual E-learning system. This includes heavy frontend handling, and light backend (or session/local storage) handling for user login/registering. Though this is not core - the game can function without, it just really need the frontend and everything else is a "nice to have" features.

- Some frontend flavour elements must be also categorized as "nice to have": user pathway and progression, gamification elements including unlocking more mini-experiences/games by completing the mini-experience/games or achieving a certain score in them...

- I'm assuming embedding multiple Unity instances in a webpage goes without major problems (right?). Another way is to simply embed the different instances in different html files by exporting and linking the games separately. At this point I'm convinced that Pippin thinks I'm obsessed with multiple scenes / multiple anything, and I'm starting to wonder why.

# Sylvain just pushed a major key design moment commit that plans to incorporate Unity embeds in a speculative dystopian diegetic web E-Learning interface. _CBT game => E-Learning CBT Game_

### Major references used for technical feasibility:

- https://docs.unity3d.com/Manual/webgl-interactingwithbrowserscripting.html
- https://api.jquery.com/data/
- https://emscripten.org/docs/porting/connecting_cpp_and_javascript/Interacting-with-code.html
- https://styled-components.com/docs/advanced#style-objects

### May 21th, 2022, 8:49 AM

After about two weeks of deliberation and prototyping various almost unrelated technical ideas around the very broad theme of CBT... (Hoping that I didn't frustrate Pippin haha)

Sylvain just found the very specific, narrowed down theme of the theme of CBT, which is the specific set of decisions occurring in the very specific moment in time in almost every species where a thing decides to move on from their parents for the first time, for good. Unification... And to speculate how this may be different (or the same?) in the future.

The technical idea, currently experimental idea, is to use the free-form of web to manipulate 3D embeds in a website with ease, and allow the sketch to communicate with that embed. The fragmented nature of that interaction is what potentially may be interesting for the player to attempt to unify concretely. Remains to test this.

The conceptual idea, also not totally clear, is to show a series of sketches where the player can break expectations in common use cases in a funny way. Then after the laughs are good and over, I would lead the user into the real premise, or more serious version of the idea, and it would feel interesting overall at that moment I think. There we go. All done. Amazing. Now to do it and be faithful and disciplined enough to defend the idea to the end, just like with the first prototype. And also to manage context-switching and memory problems, and motivation, and limited resources left.

The software engineering idea is to define a very specific domain model using concrete actors. Once I have a full dressed use case, I can create a specific scenario, based on a template that is easy to reason about, which gives me all the steps in the game. Once this is VERY clear, I can proceed, and further refine paper and code prototypes.

# Sylvain decided on a very narrow element of speculative CBT that he found interesting, which magically made everything clear. _CBT game => E-Learning CBT Game_ => Interactive Storybook Game

notes: it's about reworking the form. That's what always confuses me. How do I approach the idea's form?
notes 2: about "shitting the final idea out". Maybe when facing deadlines and hitting the realization of very constrained situation, the designer awakens and realizes they can't afford to either procrastinate or be confused or to change their mind constantly anymore. So you make a big synthesis of what you did before (aversion to loss?) and make up your mind that it may be the best idea yet. After convincing yourself it's good enough to move on, then you have a final "starting" idea?

observation: if a studio hires a designer and that designer is paid regularly / full-time, then the designer can focus on the project with clarity and focus. comparing that to an independent contractor designer who has to think about finding a full-time job, you have hardcore competing interests going on, which is going to affect the design process completely. The context of the designer matters in the methodology?

https://hmans.co/posts/2021-01-18-three-elements/
https://github.com/pmndrs/react-three-fiber
https://stackoverflow.com/questions/20526933/html-moving-phaser-into-container-div

# Added the working multimedia web prototype with the Phaser instances in it!

### (It's called "Cybertext" / Ergodic Literature.)

### May 26th, 2022 10:38 AM

It's been a while since the last update. I've created a few test asperite pixel art scenes, and now that the "form" thinking is over, I need to switch to the "content" thinking mode.

### The Tower Defence Thing

If I focus on tower defense, I still need to scale levels, difficulty, and that increases scope towards the "fun/challenging" direction, on top of "discussing" the theme or making variations of the mechanics to speak about the theme. Either way, it's hard.
If I embed the tower defense in the storybook, as one of the flickable pages to go to, then I don't have to scale up or down because the (storybook) context gives meaning to the tower defense game for free.

### May 27th, 2022 12:13 AM

It's a Carousel cybertext/storybook/RPG.

### Tue, July 19th, 4:03 PM

So I have practically not updated this process journal in almost two months. I have nothing to say about that other than feeling reluctant about doing it somehow? At that point in the project, I think I felt like, oh I killed it - I got my concept! It's all good now, no need to document it. Right. Anyways, now the project is at its fourth and final prototype. The software idea is the same - carousel metaverse app launcher thing. The good part is that as I said during the meetings, it was really the concept that I've been mulling over (without writing it down directly here, but in a separate google document). 

The desire was to express the feeling of love and appreciation for my Christian faith - put Jesus in a video game. As demo-ed during a past meeting, that was something sort of missed I think - there was a lack of subtlety and craft to the approach. Also, depending on the user's past experiences, it definitely does not convey the effect that is necessarily intended. Pippin also commented on how it could also somehow pass as a horror game (again depending on the user perspective).

After that meeting, I went on a soul search about my approach. I concluded that it wasn't really about _making a Christian game_ (it sounds stupid now), but that in the end, it's about understanding what values that I, as the designer, believe in and desire to "author" in my game. It may be selfish, it may be communication, but that's what the result is in the end: a thing that I want to see materialized.

So I had an idea following that: I felt as usual the urge to dump many characters (and portraits) in the experience, so I thought, how many characters can I fit in within my time? I thought, one of course, a deep, well done character is enough. So the conceptual click was then, then how do I make that relationship interesting across the cards of my carousel? Maybe that character stays in touch with the player between the swipes/apps of the metaverse? At that point, it was almost too easy to see the parallel between virtual online social dynamics around playful relationship making and a Christian's intense, personal and daily relationship with God the Creator through the many contexts and foils of real life. After all, a video game is analogous in many ways to things in real life, so why would relationship making be any different? At this point, I knew I was onto something. The question is always, though, how to execute the idea well? 

So, here we are with the idle clicker apps. And, merrily, I had to learn Angular this summer, which happens to be a framework that makes complex applications possible through individual small components. This allowed me to iterate through this "forest" concept in a cleaner way than it would have been without, I think. At this point, I've just committed a fully working conversation system that allows the player to click on "send a private message button" to spawn dialogues in the chat between they and an AI character - just like the player is able to gain experience by clicking on their hero avatar to progress in the quest idler interface. That last sentence made me feel funny - how interesting that video games allow people to click on other people's interface and prompt a relationship progression, just like what happens in some kind of video gamey feedback way (not to say relationships are like clickers or games, but at least it raises the issue of conscientiousness in our relationship-makings: towards what do we wish to progress? how does our relationships reflect and influence our values? how does context and intercontext influence this process?). I have many questions, and I believe the social relationship cybertext simulation thing is immensely interesting, but I have to close this diary entry now and continue working.

_About the Fire Emblem thing_

I feel like I have to explain why I had to screen share a bit of one of the cinematics of **_Fire Emblem: Three Houses_** during a meeting. During my 2 1/2 weeks hiatus on the project around June 24th - July 4th, I played a lot of Fire Emblem: Three Houses. (The game is about being playing a godly being and mercenary turned professor who decides which of his students (either commoners or nobles and future rulers) will make it or die in pursuing their beliefs). Mainly because I HAD to (it was on my bucket list for years, but I had been studying non-stop for nearly 3 years since the game's release), but I think the game is incredibly interesting and rich in terms of _how do people make religious or spiritually related games_. It also (and I played the game _after_ wondering how to make a "Christian game" deals a lot with religion and spirituality, as it happens... through its themes and character design. I had no idea of this before playing though, and the project was already at a point where I wanted to do religious/spiritual themes somehow, but I had wondered about it in earnest, and the game just honestly surprised me (after reaching one of the many endings).

Not to mention FE:3H's original (to me?) and absurd gameplay elements (the whole professor and tea party mechanics thing) that got the game look like something (3 years ago). Not wanting to create a big essay (but perhaps so, in a separate content essay as Pippin suggested before), suffice to say that the Fire Emblem (an actual legendary artifact in the games) (or in FE:3H, more directly through the Crests, can be interpreted as denoting the Holy Spirit entity - which according to the Bible... manifested itself in "tongues of fire", infusing early uneducated disciples with supernatural and powerful linguistic eloquence in Ancient Jerusalem / Greek / Roman diaspora) reminds me of the "Tolkien approach". (The Tolkien approach to Christian values is to use art for art's sake, or here, to respect video games for video games' sake / as objects.) Anyways, perhaps I fell into the Fire Emblem series as a child too (one of the only games I ever finish), but given its immense success I'm inclined to believe that it found an interesting design pattern. Fire Emblem at its core is a social relationship simulator and a tactical-RPG. It purposefully leverages chivalry, romance, and themes around moral good and virtue theory through making a top priority out of character design to tell its deep themes/story. Much like chess, playing on the highest difficulties will have the player choose to sacrifice a few characters to make it to the end of a level. Anyways, FE has a very elegant and minimalistic approach to progression and combat, using simplistic formulas for almost everything, but somehow creating a complex experience and demanding a tactical mindset from the player through all the micro-decisions it offers to the player. 

Three Houses's theme of "differing perspectives" is very direct when it comes to addressing the main ally - or enemy of the player, which is the Church of Seiros. Anyways, the main interest for me was the theological side of the Rhea / Sothis / Byleth characters, that resemble in many ways the mysteries of the Trinity. It is almost incredible how much theological perspective is offered in the design of these three characters, and the incredible loneliness and suffering of the Rhea character in relation to her mother (the goddess Sothis) and how this influences every other character in the game as well as the history that they live in is incredibly poetic and romantic, and deeply religious / spiritual. I seriously doubt that most players would realize this however, as the usual attention is on the political views, and the greyness of the characters of the story, but there is I think a gold nugget in there (after so many decades of FE iterations since the 90s). I would probably analyze this further later, but it's enough to say that the whole "BI-HUMAN/GOD-IDENTITY/LOVE/SOLITUDE/ANGUISH/NEED/PARENTHOOD and...CAUSE VS. ORIGINATION" angle seems to me like a promising way to explore both deep social relationship making dynamics and spiritual/religious/Christian origins and futures in video games or story media.