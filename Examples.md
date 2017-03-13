## Example Usage

Consider the following examples that use `pytextrank`, beginning with `stage1.py` to parse raw text:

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

  for graf in parse_doc(json_iter(path_stage0), force_encode=False):
    print(pretty_print(graf._asdict()))
```

Run a test case based on the Mihalcea paper:

    ./stage1.py dat/mih.json > out1.json
    ./stage2.py out1.json > out2.json

```
0.1286	types systems
0.0922	mixed types
0.0711	minimal set
0.0643	systems
0.0546	strict inequations
0.0474	considered
0.0461	types
0.0368	natural numbers
0.0355	minimal supporting set
0.0355	set
0.0351	solutions
0.0321	linear diophantine equations
0.0291	linear constraints
0.0286	solving
0.0275	corresponding algorithms
```

NB: results for this implementation are intended more to be used as *feature vectors*, 
not as academic paper summaries.


Run another test based on [Williams](http://mike.place/2016/summarization/), using text from a
*[Wired](https://www.wired.com/2016/03/googles-ai-wins-pivotal-game-two-match-go-grandmaster/)*
article:

    ./stage1.py dat/lee.json > out1.json
    ./stage2.py out1.json > out2.json
    ./stage3.py out1.json out2.json > out3.json
    ./stage4.py out2.json out3.json > out4.md

Which produces `out4.md` as a summary:

> **excerpts:** The Korean-born Lee Sedol will go down in defeat unless he takes each of the match's last three games. Game Three is set for Saturday afternoon inside Seoul's Four Seasons hotel. Lee Sedol is widely-regarded as the top Go player of the last decade, after winning more international titles than all but one other player. Although AlphaGo topped Lee Sedol in the match's first game on Wednesday afternoon, the outcome of Game Two was no easier to predict. In his 1996 match with IBM's Deep Blue supercomputer, world chess champion Gary Kasparov lost the first game but then came back to win the second game and, eventually, the match as a whole. But AlphaGo could not.

> **keywords:** first game, google ai, all-important match, lee sedol, more win, alphago, wednesday, downtown seoul, seasons hotel, world chess champion gary kasparov, saturday afternoon, game two, game

These results show a summarization similar to slide 30 of the talk; 
however, this approach is more amenable to:

  * bootstrapping work with new documents about a specific topic
  * producing results ready for use in a search engine or recommender system


## NB: Unicode

Note the `force_encode` flags on some of the function calls.
This forces `utf-8` encoding, in case the input has characters that couldn't be handled otherwise.
That may require some post-processing for your use cases -- 
see examples functions in the `stage4.py` code.
This is **turned off** by default.