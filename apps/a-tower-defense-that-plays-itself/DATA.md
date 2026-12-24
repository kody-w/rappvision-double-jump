# Opus 5.6 turns red balls into 300 monsters and still fails 4 checks: the data

Written for a person or an AI that wants to reuse this episode.

- `scores.json`: the wish, the climber, the 11 checks (`cards`: id to plain name), and every version (`takes`): its
  file, its SHA-256, the checks it passed and its score.
- `take-NN.html`: each version of the page, whole and runnable. `take-00.html` is the page before the climb.
- `index.html`: the switcher used by the live replay.

How a score is made: a program opens the page in a real browser and tests what it does. Each version was judged
3 times and a check counts when most looks pass. The climbing AI was told what 7 checks ask for, but not about the other 4, and could not read the program. A score is about this
one page and one wish; it does not rank AI models.
