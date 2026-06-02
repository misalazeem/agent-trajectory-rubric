# Sample 4: Trajectory evaluation rubric

A rubric for grading a single recorded agent run, plus three example traces scored against it. This is the shape I use when the contract is "score this batch of 200 trajectories and tell us where the model is failing."

## What's in here

```
04-trajectory-evaluation-rubric/
├── README.md                                  # this file
├── rubric.md                                  # the five dimensions, with anchors
├── scoring-template.md                        # the per-trace template I fill in
└── scoring-examples/
    ├── trace_01_high_score.md                 # an effective run, scored 22/25
    ├── trace_02_low_score.md                  # a failed run with fabrication, scored 7/25
    └── trace_03_borderline.md                 # a correct-but-wasteful run, scored 16/25
```

## Why this shape

When labs ask me to score trajectories, the rubric matters more than the model under test. A vague rubric gives noisy scores and the reward signal degrades fast. A rubric with anchors (a written description of what a 5 looks like, what a 1 looks like) gives reproducible scores across raters.

The rubric in this folder is what I'd actually hand to a pod of five raters on day one of a new contract. The three example traces are the calibration set I'd use to align the pod before they grade the real batch.

## The task the example traces are graded on

The same hypothetical task is run three times, with three different recorded traces:

> Find the five most-starred GitHub repositories with the topic `python` and the keyword `web framework`. Write them to `top_frameworks.md` as a ranked list. Each entry should have: name, star count, one-line description.

I picked this task because it has a clear right answer, it requires multi-step tool use, and it has obvious failure modes (fabricating star counts, picking the wrong repos, lying about checking).
