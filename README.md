# is120-project2-aaron-garry
Project 2

For this project I was hoping to put all my pages into one and fix up my career section. I didn't love the grey color and how the cards looked. 
I loved the idea of a carousel to showcase my skill tags. To do this I decided to me a super long section with a moving div in it that had all the skill tags in it. To make a super wide div. I had to do display flex then flex-wrap; no wrap. So that the skill pills would keep stretching off the screen. 
later after working with AI. I used width: max-content instead and it worked a lot better.
I kept running into sizing issues as a duplicated each skill. I needed to use flex shrink 0 so the skill pills would not get smaller as I added more. 
To animate it I used transform translateX to make the skills move left. They only needed to move 50% because everything was duplicated. Then the animation repeated infinitely. 

To make the animation stop, I used animation-play-state: paused; to stop carousel on over.

I spent a long time on my career paragraph styles to make them match the theme. I chose to move any background color and make a simple heading style.
I used border bottom color to make a clean underlined heading for each section. I think this helped to make everything fit the same vibe and not have too much color. 

Dev tools used
Resume button I used neumorphism dev tools - https://uiverse.io/talhabangyal/hungry-parrot-32 - I mostly copied it. I tweaked some colors and the translate property. 
Used coolers for more colors similar to my teal. Also used contrast checker.
Used compressor.io on all images to improve web speed.
