My thinking

How I built it: I chose the release tracker because it combines visual design with a real problem: knowing what is releasing next and what is holding it up. I began with a plain working skeleton, then added design and features in small rounds, checking each one and changing what did not feel right. It is a single HTML file with CSS and JavaScript, deployed on Vercel.

UI/UX choices

The first screen has a record player, so it feels like a music studio and not a spreadsheet.
Each status is written in words, so you don't have to rely on colour.
Upcoming and past releases are in separate tabs, with filters close by.
Music plays only when you ask, and song choices stay hidden until you need them.
The first page felt too full, so I removed some text and made the player smaller.
I added a few extras: a record that slides out of its cover, colours that change with the song, and charts you can interact with.

Tools: Claude for coding, pinterest for inspiration , GitHub for the code and Vercel for hosting.

What I'd add next: 
A shared database, so the whole team sees the same releases.
A "Why is it blocked?" note on each release.
Login for team members, so only they can make changes.
A history showing who changed what and when.
