# IASoft Insight Measurement & AI Usage Policy

| Document Number | Revision | Description | Revision Date |
| --- | --- | -- | -- |
| CWP-UAI-002 | 0.0.1 | Rough Hand Written Draft | 19th Dec 2026 |

Insight Levels replace our previous Trust Levels based AI usage policy where we measured who typed what instead of who understood what.

## Background

- Spectrum of "AI-Assisted Coding" (from mechanical generation to vibecoding)
- What about raw "hands only" coding? (Non practical in 2027, Stackoverflow point, productivity hit for no gain)
- Vibecoding (far extreme) is outside every level and we're against (better word?) it.
- Previous policy, why we believe it is no longer the best approach (Typing-vs-Understanding)
- How do we define "understand"? Next section tries to tackle this.

## Definition of Insight

- To us all that a computer program does is transforming data and modifying state. A program is fully explained by how it transforms the data and modify the computer state.

Insight is the inherit understanding/sight an engineer has into a given section of a codebase. Below `E` refers to the engineer, `C` refers to the section of the codebase in question. 

1. Can `E` explain *what* `C` is doing?
    - Sublevel 1: Can explain what the output memory (data) will be given the input memory (data) and state
    - Sublevel 2: Can explain what the final memory-and-state will be given the starting memory-and-state
  
2. Can `E` explain *how* `C` is doing *what* it is doing?
    - Sublevel 1: Can give the core/important set of transformations happening to the memory (data) and state, in sequential order.
    - Sublevel 2: Can give step by step, complete set of transformation happening to the memory and state (While inspecting the code, memorizing is not a requirement).

3. Can `E` explain *why* the `C` is written like it is?
    - Sublevel 1: Can explain why the current design/approach was/could-have-been chosen, the costs and benefits comparison to other designs/approaches.
    - Sublevel 2: Can prove logically why exactly the code works and can predict exactly what would happen when a given change is introduced.

Below #x.y means, sublevel y of x. Being able to do a higher sublevel means being able to do all the sublevels and levels below. If someone can do #2.1 but cannot do #1.2 then their insight level for that code should be marked #1.2, not #2.1. That is being marked as a given sublevel comes with the requirement of being able to do everything below that level.

It doesn't matter if the engineer wrote, the section of code in question, by hand, copy pasted from somewhere (given licensens allow), an AI generated it or a magical paper fell from the sky with the code in it. If an engineer can do #3.2 then it is defined to be the highest insight level. Yes, that means if AI generates a whole system worth of kernel code, but an engineer studies it to get to a point where they can do #3.2, then that is still considered the highest insight level. Who wrote what (enigneer id, or AI trailers) are still recorded for auditing and record keeping, but who wrote what is completely decoupled from the insight levels.

## Insight Levels

6 levels in total

- Level 5 (Can do #3.2)
- Level 4 (Can do #3.1)
- Level 3 (Can do #2.2)
- Level 2 (Can do #2.1)
- Level 1 (Can do #1.2)
- Level 0 (Can do #1.1)

#1.1 is the bare minimum, if an engineer cannot do #1.1, then they should no longer be involved in the project.

## TODO

- How to handle review
- How to label codebase (old trust level map works still but need a proper spec.)
    - When a specifc section of the code is marked Insight Level x, that means at least one engineer in the team must have insight level x into that code. If that is no longer the case, further development should be paused till at least one engineer gets to that level.

## Known Probelms (out of scope for now)

- Whose insight and when? What if the engineer who has the insight leaves?
    - This is out of the scope for now given I'm the only engineer IASoft has and I never plan to leave. When IASoft grows to a point where it can afford to hire other people, worry about this then.
