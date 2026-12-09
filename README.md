# ![Emberworks](assets/emberworks.svg)

**Explore. Build. Ship. Repeat.**

I’m Mark Hall, a senior full-stack engineer. Emberworks is my independent AI software laboratory, where I explore what one developer can build with AI. Sometimes that means giving a small model the tools to finish a job. Sometimes it means building a dungeon and letting the model narrate what happens when you open the door.

[Engineering notes](https://markbhall.dev/) · [X @raydestar](https://x.com/raydestar) · [LinkedIn](https://www.linkedin.com/in/mhall0808/)

## Agents you can put to work

**[Sir Thaddeus](https://github.com/raydeStar/sir-thaddeus)** is a local-first AI assistant with a butler’s manners. Connect a model on your machine, ask it to find something in your files, and see which tools it used and what it found. [Windows release](https://github.com/raydeStar/sir-thaddeus/releases/latest) · [First run](https://github.com/raydeStar/sir-thaddeus/blob/master/docs/FIRST_RUN.md)

**[HireZero](https://github.com/raydeStar/HireZero)** gives you a team of AI employees and an owner’s desk to review their work. Try giving Marketing a brief. You approve the job and its spending limit before it writes a private draft. [Hosted demo · Google sign-in](https://app.hirezero.app) · [Run locally](https://github.com/raydeStar/HireZero#build-and-run)

## Games and creative tools

**[Grand Adventure Engine](https://github.com/raydeStar/grand-adventure-engine)** runs a multiplayer text RPG in your browser or Discord. In Moonfall, you can talk your way into trouble. The C# engine rolls the dice and remembers the consequences. The AI tells the tale. [Player guide](https://github.com/raydeStar/grand-adventure-engine/blob/master/docs/player-guide.md) · [Self-host with Docker](https://github.com/raydeStar/grand-adventure-engine#run-it-yourself)

**[Framewright](https://github.com/raydeStar/framewright)** is a storyboard and film pre-production studio. Open the sample project, compare two versions of a shot, and pick the frame that belongs in the cut. The studio has a Windows release. Music generation and paired-tablet review are previews. [Download the studio](https://github.com/raydeStar/framewright/releases/latest)

**[Reference Asset Compiler](https://github.com/raydeStar/reference-asset-compiler)** takes reference art into Blender and Unreal Engine, with a person reviewing the mesh and paint along the way. Walk through Stillwater to see the assets in a scene, or compile the sample crate with Blender and no AI model. [Explore Stillwater in your browser](https://markbhall.dev/stillwater/) · [Build the crate](https://github.com/raydeStar/reference-asset-compiler/tree/main/examples/crate)

[![Stillwater, a lakeside village built with assets from Reference Asset Compiler](https://markbhall.dev/stillwater/stillwater-teaser-v1.webp)](https://markbhall.dev/stillwater/)

## Experiments you can repeat

**[Agent Experiment Kit](https://github.com/raydeStar/agent-experiment-kit)** is a Python CLI and CI check for people tuning agents. It compares paired runs and asks whether a gain repeats and holds up on fresh tasks. The synthetic quickstart lets you watch a change pass, then turn down the gain and watch it fail. [Install from PyPI](https://pypi.org/project/agent-experiment-kit/) · [Run the example](https://github.com/raydeStar/agent-experiment-kit#try-it-in-five-minutes)

On one fresh 20-task scorecard, the same 1.2B local model completed **4/20 tasks on its own and 15/20 with Sir Thaddeus**. That measures what the tools and harness let the model accomplish. On a separate, stabilized MMLU-Pro slice, both scored **10/20**. I publish the limits alongside the wins. [Results and controls](https://github.com/raydeStar/sir-thaddeus#measured-not-guessed) · [Research method](https://github.com/raydeStar/sir-thaddeus/blob/master/docs/RESEARCH_METHOD.md) · [Local Benchmark Runner](https://github.com/raydeStar/local-benchmark-runner-public)

## Beyond the lab

I contribute upstream in Python and TypeScript, alongside my C#/.NET work here. OpenClaw merged my fixes for [relocated Workshop skills](https://github.com/openclaw/openclaw/pull/145396) and [clearer tool validation errors](https://github.com/openclaw/openclaw/pull/172453). Unsloth Zoo merged my fix for [separating streamed reasoning from the answer](https://github.com/unslothai/unsloth-zoo/pull/769).

For a look at building a game on a jam clock, I wrote about the knight who kept breaking in *Clanker Heroes*. [Read the MegaJam field notes](https://markbhall.dev/writing/making-clanker-heroes/)
