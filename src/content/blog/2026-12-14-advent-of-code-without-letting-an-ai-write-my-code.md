---
title: 'Advent of Code 2026 Without Letting an AI Write My Code'
description: 'Twelve days of writing algorithms myself again, with a paper notebook, no Copilot, and the uncomfortable discovery of how lazy my brain has become.'
date: 2026-12-14
tags: ['advent-of-code', 'typescript', 'ai', 'career']
draft: false
---

Last week I wrote about [rebuilding a website with Claude Code](/blog/2026-12-07-rebuilding-a-tree-nursery-website-with-claude-code/), where I barely wrote a line of code myself.
This week is the opposite.
For [Advent of Code 2026](https://adventofcode.com/) I set myself one rule, and I wrote it into the README of [the repo](https://github.com/RobinReinecke/aoc2026) on day one:

> So, I will use the Advent of Code to get back to what I really love: Thinking.
> No LLMs, no automatic line completion.

That second line was a lie, or at least sloppy wording.
I kept the normal TypeScript IntelliSense that VS Code ships with, because I'm not a monk.
It knows that `readFileSync` exists and what a `Map` has on it.
What I turned off was GitHub Copilot and anything else that guesses the next ten lines for me.
Every algorithm in that repo had to come out of my own head.

It mostly did.
Here is the honest scoreboard.

![A grid of Advent of Code stars for twelve days with two parts each. All stars are gold, meaning my own idea and my own code, except part 2 of day 9 and part 2 of day 10, which are teal, meaning I checked my idea with an AI first and then wrote the code myself. Part 2 of day 12 is an empty dashed outline labelled "No puzzle?!".](/images/aoc-2026-stars.svg)

## The first days were embarrassing

I expected day 1 to be a warm-up.
It was, but not in the way I hoped.
The puzzle itself was simple: count how often each number appears, sort, multiply a few of them.
What was hard was the part before the code.
I sat in front of an empty `task.ts` and noticed that I had forgotten how to _start_.
For the last few years my workflow has been to describe the problem and then review what comes back.
Turning a problem into steps, in my head, from nothing, felt like using a muscle that I hadn't exercised in years.

What helped was rewriting.
I wrote a first version, it gave the wrong answer, and instead of staring at it I rewrote it so a stranger could read it.
Proper names, one step per line, no clever one-liners.
Almost every time, the bug showed up during the rewrite, because readable code doesn't leave much room to hide.
That's not a new insight, but it's one you forget when an agent writes all the code and you only skim the diff.

By day 2 or 3 the muscle was back.
I would read the puzzle, have an idea for the solution, and just write it.
It wasn't instantly correct, but it felt way better.

My frustration levels are documented in the repo, by the way.
Every solution starts with the same guard for the input file, and the error message tells you how the day went:

```ts
throw new Error('noooooo'); // day 1
throw new Error('still noooooo'); // day 2
throw new Error('hell no'); // days 5 to 7
throw new Error('no ice cream for you'); // day 9
throw new Error('dude'); // day 12
```

Day 7 also has a parser that throws `'WHAT THE FUCK MAN'` when a line doesn't match any of the three regexes.

## Pen and paper, like at university

Something I didn't plan: a physical notebook ended up next to my keyboard.
Some puzzles were hard to think about without drawing them.
Grids, graphs, which index moves where after a rotation.
So I sat there with a pen, drew boxes and arrows, crossed things out, and drew them again.
It felt exactly like the evenings at university, when I tried to understand an algorithm by simulating it by hand.

Some days were also simply math.
On day 6 I had to rebuild a grid of lights from an adjacency list and then map grid positions to real positions, which ended in a small linear system.
I solved it with [Cramer's rule](https://en.wikipedia.org/wiki/Cramer%27s_rule), a thing I last used in an exam.
Day 8 generated a password from a string that would have been about 10^14 characters long, so building the string was not an option.
The trick was to walk backwards from a position to where its character came from in the seed, and the length after `n` steps is a sum that a certain German solved in primary school:

```ts
// Length after N steps: `seed.length + ( 1 + 2 + ... + N)`. Thanks Gauß!
const stepLength = (n: number) => seed.length + (n * (n + 1)) / 2;
```

To find the step for a position, I put that formula into the quadratic formula and took the ceiling.
I would never have written that line with Copilot on, because Copilot would have written something else first, and I would have accepted it.

## Where I needed help

I said "mostly", so let's talk about days 9 and 10.

Day 9 was about a damaged circuit board with traces that look like pipes (`|`, `-`, `F`, `7`, `L`, `J`), and you had to fill in the damaged tiles.
Part 1 was fine: keep filling every tile that has exactly one possible shape until nothing changes.
Part 2 added a rule that no repair may close a loop, except the very last one.
Day 10 had robots on a map that need to reach a shelter.
Part 1 was a plain BFS per robot.
Part 2 switched to broadcast mode, where every instruction moves all robots at once, so the state is the position of every robot together.

For both I had ideas.
For day 9, backtracking: guess the tile with the fewest options, recurse, undo on a dead end.
For day 10, a search over all robot positions together.
But I could not tell if they would finish on the real input.
The examples in Advent of Code are always tiny, and the real input is where your nice idea either runs in a second or gets OOM instantly.
Implementing an idea for two hours to find out it's too slow is the kind of frustration that makes people (like me) stop on day 10.

So I broke my rule a little.
I described my idea to an AI and asked whether it would work and what would blow up.
For day 10 the answer was clear: the plain BFS over all robot positions would run out of memory, so I should search with A* and a lower bound.
Then I closed the chat and wrote it myself.
The comment is still in the code:

```ts
// Broadcast mode: every instruction moves all robots at once, so the state is
// the positions of all robots together.
// Search these states with A* instead of BFS. BFS ran out of memory...
```

The lower bound is one of my favorite lines of the whole month.
Every instruction moves a robot at most one step, so you need at least as many instructions as the robot furthest away from its shelter needs:

```ts
const lowerBound = (robots: Position[]) => Math.max(...robots.map(distanceToShelter));
```

It's small, it's obviously correct once you see it, and it's the difference between a crash and an answer.

And honestly, as a sparring partner the AI was great.
It didn't solve the puzzle for me, it told me which of my ideas was worth.
That is a good way to use these tools.

## The temptation

But here is the part that scared me a bit.
Every time I had that chat open, the urge to type "now just write it" was huge.
Not a small itch, a real pull.
The solution was right there, one prompt away, and my brain kept asking why we were doing this the hard way.

<figure>
  <img
    src="/images/memes/distracted-boyfriend.jpg"
    alt="Distracted Boyfriend meme: a man walking with his girlfriend turns around to look at another woman passing by, while his girlfriend stares at him in disbelief."
    width="560"
    height="373"
    loading="lazy"
  />
  <figcaption>Me, my half-finished backtracking algorithm, and the chat window that says "Want me to implement this?"</figcaption>
</figure>

That is the shocking discovery of this month, and it has nothing to do with Advent of Code.
After a few years of working with LLMs every day, my brain has gotten lazy.
It doesn't _want_ to think through a hard problem anymore, because it knows there is a shortcut.

I keep thinking about my time at university.
I spent hours on "how do I write `malloc` in C" and even more hours debugging my segmentation faults.
It was miserable and it was the best training I ever got.
It taught me to keep a model of memory in my head, to be patient with a bug, and to not trust code I don't understand.
I'm quite sure I can't get those hours back by accident anymore.
The only way to keep that muscle is to use it on purpose, and the tools make it very easy not to.

## What I didn't like

Not everything was fun, and I don't want to pretend it was.

The parsing got old fast.
Almost every day started with the same ritual: read the file, split it, write three regexes, convert strings to numbers, handle the one line format that only shows up in the real input.
Day 7 alone needed three regexes before I could think about the actual problem.
After the fifth day of this, it felt like boilerplate, and boilerplate is exactly what I'd normally let an AI write.
Which is a bit ironic.

The difficulty also jumped.
From day 7 on, most second parts were a different puzzle that happened to share the input with the first.
Day 7 part 2 turned "follow the references" into "build and solve a system of linear equations".
Day 11 part 2 meant working backwards through a list of conditional instructions and tracking ranges of `BigInt`s to count every start value that ends at 2026.
Day 12 had rooms that contain rooms that contain rooms, nine layers deep, with a summary of door-to-door distances per layer, and that was only part 1.
These are great puzzles.
But I did most of them in the morning before work, and at some point it stopped feeling like a hobby and started feeling like a second job.

<figure>
  <img
    src="/images/memes/hide-the-pain-harold.jpg"
    alt="Hide the Pain Harold meme: an older man smiles at the camera while his eyes look clearly unhappy."
    width="360"
    height="451"
    loading="lazy"
  />
  <figcaption>Writing the third regex of the morning before even reading the real task.</figcaption>
</figure>

## And then it was over

On December 12 I solved day 12 part 1 and went looking for part 2.
There was none.
It told me that I still missed two stars, so I went back and solved the ones I skipped.
But then... I was done.

<figure>
  <img
    src="/images/memes/travolta.gif"
    alt="Confused Travolta meme: a man looks around in a room."
    width="480"
    height="270"
    loading="lazy"
  />
  <figcaption>Me on December 12 after solving part 1.</figcaption>
</figure>

Turns out Advent of Code has been twelve days long since 2025, which I missed.
And the final day never had a real second part, the last star is a gift for collecting all the others.
I'm not complaining about the shorter event.
Given how much the last days took out of me, twenty-five of them would have ended with me quitting somewhere around day 16.

## Please, write some code yourself

Here's where I land after twelve days.

I'm not going back to writing everything by hand at work, and I don't think anyone should.
Last week's post is proof that an agent makes me a lot faster on the boring parts.
But I'm worried about where our industry is heading.
We are training a generation of engineers, me included, to review code instead of writing it, and to accept an answer instead of building one.
Reviewing is a real skill, but you can only review well what you could have written yourself.
If nobody writes the hard parts anymore, then in a few years nobody can judge if the AI wrote them right.

The worst part is that it doesn't feel like losing anything.
It feels like being productive.
You only notice the gap when the tool isn't there, and you sit in front of an empty file and have forgotten how to start.

So here's my appeal.
Pick something, anything, and solve it without the autocomplete that thinks for you.
Advent of Code is over for this year, but the old puzzles are all still online.
Or write that small tool you always wanted, by hand, badly, with a notebook next to the keyboard.
Use the AI as a sparring partner if you get stuck, that's fine, I did too.
But let your brain do the heavy lifting from time to time.
It still knows how, it just needs to be reminded.
