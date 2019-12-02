# Phrase list

We need an array of phrases to be chosen at random. The `level` and `easiness` can be used to create a random order in which the phrases will be introduced.

```
phrases = [ 
  { // DEFINITION
    "uid": <unique string>
  , "literal": [ <image>, ... ]
  , "phrase": <string>
  , "meaning": <string>
  , "explanation": <string>
  , "audio": <url>
  , "examples" [
      { "cloze": <string with []>
      , "expected": <string to place in []>
      , "level": < 0 = exact phrase, 1 = minor modification, 2 = major modification>
      }
    , ...
    ]

    // DYNAMICS
  , "format": <string to define which other meanings have the same structure>
  , "easiness": <manually determined number>
  , "level": <A1 - C2>
  , "tags": [ <category string>, ...]
  }
, { ... }
]
```
# Score

For each user, we generate a map of the words that have already been seen. Words that have been shown and incorrectly selected will be shown again sooner those that have a high correct/shown ratio. New words will appear at a regular pace.
```
seen = { 
  <uid>: {
    shown: <integer>
  , correct: <integer>
  , mistakenFor: {
      <uid>: <integer>
    , ...
    }
  }
, ... ]

The first time a word is seen, there will be a 1/4 chance of choosing its meaning correctly. This will be 1/16, 1/64, 1/256, 1/1024 on the fifth try. When a word has been correctly identified 5 times in a row without a mistake, it will be clear that the user knows it. A word that is correctly identified can wait M + W^n times before it is shown again, where n is the ratio correct/shown, M is the minimum number of words to wait, and W (wait) needs to be determined.

We order the `phrases` list semi-randomly, sometimes putting a more complicated expression sooner than expected, for foreshadowing. After it has been shown, it will be requeued, and its place will depend in part on its easiness, so complicated phrases that are wrongly chose will not appear so often.

# Layout

<Header />
<Image />
<Phrase />
<Meanings />
<Navigate|Footer><Back /><Forward /></Navigate>

Forward is disabled unless Back has been used to review earlier examples.
