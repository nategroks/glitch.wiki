glitch is what happens when a system info tool puts on a clean shirt and stops trying to impress anybody.

# What is this thing?

glitch is a tiny C program that prints a short, sharp snapshot of your system along with a vaporwave banner that looks like it wandered in from a 1980s future that never happened.

No plugin ecosystem. No 40-command “getting started” guide. You run it, it tells you what machine you are on, and then it politely leaves the stage.

It’s written with the same attitude as suckless tools: keep it small, keep it understandable, and if a feature can’t justify its existence in one sentence, it probably doesn’t belong here.

# Why is it helpful?

You know that moment when you log into a box and think, “What did I just ssh into?”

glitch fixes that.

It gives you the essentials:

* Distro, kernel, CPU, memory

* A few carefully chosen extras

* A banner that makes your terminal screenshot look like you occasionally go outside

# It’s made for people who like:

* Clean dotfiles

* Predictable output

* Software they can actually read

If you want to change what it prints, you don’t open a labyrinth of config files. You open the C source, make the change, recompile, and you’re officially “that person who actually knows what their tools are doing.”

# Why is it fast?

Because it refuses to be dramatic.

* Written in C

* Tiny codebase

* Minimal syscalls

No ten-layer abstraction stack

glitch doesn’t spawn 12 subprocesses to ask your machine how it feels today. It just grabs the info it needs, prints it, and exits before your brain finishes thinking, “Is it running?”

Less work, fewer moving parts, fewer things to break. It treats CPU cycles and memory like they cost actual money.

# How does it fit the suckless mindset?

glitch keeps the rules simple:

* If it bloats, it goes.

* If it needs a manual longer than a page, rethink it.

* If you can’t explain the code to a slightly grumpy C programmer in one sitting, simplify it.

* No framework. No theme engine pretending to be a utility. Just a small, direct tool that tries very hard not to waste your time.

You want loud, overcomplicated, and slow? There are plenty of options.
You want something you can understand in an evening and bend to your will with a few lines of C, that’s glitch.

# Security, entropy, and the “encrypted vaporwave” bit

Now for the fun part: the “encrypted vaporwave fetch app” angle.

Under the hood, glitch isn’t just slapping ASCII art on your screen; it’s churning through data and reshaping it into high-variance visual noise. That makes it surprisingly handy if you live in the world of:

* SSH-heavy workflows

* CTF challenges

* Pen-testing labs

* General “let’s poke this system and see what breaks” security research

Here’s how it fits that world without pretending to be OpenSSL:

Entropy you can see
glitch gives you a noisy, visually scrambled banner driven by real state on the machine. It’s not a certified RNG, but it is a quick way to surface non-trivial, hard-to-guess patterns on screen. Good for demos, teaching entropy concepts, and getting a feel for how small changes in input explode into different output.

A harmless entropy sidekick
Because it’s small and deterministic from code you can read, glitch is a nice “side-channel toy” for security people: something you can run in a tight loop, capture output from, and use as an extra stir-stick in local randomness experiments or CTF gadgets. You still lean on proper system entropy (/dev/urandom, etc.) for real crypto, but glitch gives you a fun, inspectable layer of visualized chaos to mix in or reason about.

Great for CTF & lab environments
In CTFs, labs, or training boxes, glitch makes it obvious at a glance what host you’re on and gives you a stream of structured-but-loud output you can play with:

Feed it into parsers, filters, hashers

Use it as an input source for toy ciphers or encoding challenges

Show students how “encrypted-looking” output differs from obvious patterns

Good taste, not snake oil
glitch is not a crypto library, not a key generator, and not a replacement for real randomness. It’s a small suckless-style tool that happens to produce high-variation output and lean on “encrypted” aesthetics in a way security folks can appreciate and tinker with.
Use it around SSH, CTF, and pentest workflows as:

A quick system fingerprint

A visual entropy probe

A teaching / demo companion

But when it’s time to generate keys, you still reach for the grown-up tools.

In short: glitch won’t write your thesis on applied cryptography, but it will make your terminals, screenshots, and lab boxes feel like they’re alive, noisy, and just a little bit dangerous in the right way. 🦇💻