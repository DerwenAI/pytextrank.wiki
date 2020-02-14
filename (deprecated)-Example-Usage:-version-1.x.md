**Note: these instructions have been archived since they only apply for the deprecated 1.x version of the PyTextRank package.**
---

First, check out this example [Jupyter notebook](https://github.com/DerwenAI/pytextrank/blob/master/archive/example.ipynb)

## Statistical Parsing

The following examples go into more detail for using `pytextrank`, beginning with `stage1.py` to parse the segmented sentences from a text:

```
from pytextrank import json_iter, parse_doc, pretty_print
import sys

## Stage 1:
##  * perform statistical parsing/tagging on a document in JSON format
##
## INPUTS: <stage0>
## OUTPUT: JSON format `ParsedGraf(id, sha1, graf)`

if __name__ == "__main__":
    path_stage0 = sys.argv[1]

    for graf in parse_doc(json_iter(path_stage0)):
        print(pretty_print(graf._asdict()))
```

## Ranked Keyphrases

Then use `stage2.py` to collect the keyphrases from a parsed document:

```
from pytextrank import normalize_key_phrases, pretty_print, render_ranks, text_rank
import sys

## Stage 2:
##  * collect and normalize the key phrases from a parsed document
##
## INPUTS: <stage1>
## OUTPUT: JSON format `RankedLexeme(text, rank, ids, pos)`

if __name__ == "__main__":
    path_stage1 = sys.argv[1]

    graph, ranks = text_rank(path_stage1)
    render_ranks(graph, ranks)

    for rl in normalize_key_phrases(path_stage1, ranks):
        print(pretty_print(rl._asdict()))
```

Now, try running a test case based on the Mihalcea paper:

    ./stage1.py dat/mih.json > out1.json
    ./stage2.py out1.json > out2.json

```
0.1275	systems
0.0901	mixed types
0.0717	minimal set
0.0637	types systems
0.0524	strict inequations
0.0459	considered
0.0450	types
0.0361	natural numbers
0.0358	minimal generating sets
0.0358	set
0.0356	solutions
0.0314	linear diophantine equations
0.0283	linear constraints
0.0279	solving
0.0262	inequations
0.0262	nonstrict inequations
```

Note that the results for this implementation are intended more for use as *feature vectors* in machine learning, not as academic paper summaries.


## Extractive Summarization

Next, use `stage3.py` to determine the Jaccard distance between a document's feature vector produced by `pytextrank` and each of its sentences:

```
from pytextrank import pretty_print, rank_kernel, top_sentences
import sys

## Stage 3:
##  * calculate a significance weight for each sentence, using MinHash to
##  * approximate Jaccard distance from key phrases determined by TextRank
##
## INPUTS: <stage1> <stage2>
## OUTPUT: JSON format `SummarySent(dist, idx, text)`

if __name__ == "__main__":
    path_stage1 = sys.argv[1]
    path_stage2 = sys.argv[2]

    kernel = rank_kernel(path_stage2)

    for s in top_sentences(kernel, path_stage1):
        print(pretty_print(s._asdict()))
```

Then `stage4.py` takes output from the above to summarize:

```
from pytextrank import limit_keyphrases, limit_sentences, make_sentence
import sys

## Stage 4:
##  * summarize a document based on most significant sentences and key phrases
##
## INPUTS: <stage2> <stage3>
## OUTPUT: Markdown format

if __name__ == "__main__":
    path_stage2 = sys.argv[1]
    path_stage3 = sys.argv[2]

    phrases = ", ".join(set([p for p in limit_keyphrases(path_stage2, phrase_limit=12)]))
    sent_iter = sorted(limit_sentences(path_stage3, word_limit=150), key=lambda x: x[1])
    s = []

    for sent_text, idx in sent_iter:
        s.append(make_sentence(sent_text))

    graf_text = " ".join(s)
    print("**excerpts:** %s\n\n**keywords:** %s" % (graf_text, phrases,))
```

Now try running another test based on [Williams](http://mike.place/2016/summarization/), using text from a *[Wired](https://www.wired.com/2016/03/googles-ai-wins-pivotal-game-two-match-go-grandmaster/)* article:

    ./stage1.py dat/lee.json > out1.json
    ./stage2.py out1.json > out2.json
    ./stage3.py out1.json out2.json > out3.json
    ./stage4.py out2.json out3.json > out4.md

Which produces `out4.md` as a summary:

> **excerpts:** The surprisingly skillful Google machine, known as AlphaGo, now needs only one more win to claim victory in the match. The Korean-born Lee Sedol will go down in defeat unless he takes each of the match's last three games. Lee Sedol is widely-regarded as the top Go player of the last decade, after winning more international titles than all but one other player. Although AlphaGo topped Lee Sedol in the match's first game on Wednesday afternoon, the outcome of Game Two was no easier to predict. In his 1996 match with IBM's Deep Blue supercomputer, world chess champion Gary Kasparov lost the first game but then came back to win the second game and, eventually, the match as a whole. But AlphaGo could not.

> **keywords:** match, techniques, the google ai, seoul, wednesday afternoon, skillful google machine, grandmaster lee sedol, more win, alphago technique, four seasons hotel, second game, search engine results, wednesday

These results show a summarization similar to slide 30 of the talk; 
however, this approach is more amenable to:

  * bootstrapping work with new documents about a specific topic
  * producing results ready for use in a search engine or recommender system

---

## Notes about Unicode

Unicode issues may require some post-processing for your use cases -- see the following example functions for a cheap hack that works:

```
def de_byte (lexeme):
  """a cheap hack, b/c unicode is hard"""
  return lexeme[1:].strip("'")


def de_byte_phrase (phrase):
  """a cheap hack, b/c unicode is hard"""
  return " ".join([de_byte(l) for l in phrase.split(" ")])
```