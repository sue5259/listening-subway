# Listening Subway

**Does an algorithm know my musical taste better than I do?**

Listening Subway compares two kinds of listening, drawn as a subway map:

- **Intentional** — songs I chose myself (Spotify account 1 → Last.fm account 1)
- **Algorithmic** — songs Spotify Autoplay played after the same first song (Spotify account 2 → Last.fm account 2)

Every song is a station, every listening session is a line (A, B, C… are mine; 1, 2, 3… are Autoplay's), and a song both routes passed through is a crossing.

**Live site:** https://sue5259.github.io/listening-subway/

The page opens with my own records (Oct 11–25, 2026) as a sample. Visitors can clear the sample in **Records** and map their own listening — imported from Last.fm or added by hand. Visitors' records stay in their own browser.

The whole site is one file: `index.html`.

## P2 · Half Ticket

**Half Ticket** is the follow-up project: two strangers whose listening lines cross each get half of one concert ticket, write each other one letter with a recommended song, and join the two halves at the venue to enter together.

**Live site:** https://sue5259.github.io/listening-subway/half-ticket/

It is a phone-first prototype in one file: `half-ticket/index.html`. It can load a Listening Subway record file (Export JSON) to draw your line. Live pairing between two phones only works inside the Claude artifact version; here, use "혼자 합치기" or "한 화면에서 합치기".

— Yeseo Son
