# 🛠️ Reverse Engineering Practice

A collection of small reverse engineering challenges (crackmes) for learning how programs work under the hood: reading assembly, using debuggers and disassemblers, and figuring out what a binary is really doing. Each challenge is a compiled binary with a hidden flag, plus my writeup of how I solved it.

New challenges (and new tools and techniques) will be added over time.

> 🤖 **Note:** the binaries in this repo were made by AI ([Claude](https://claude.ai)) specifically for practice and learning. The writeups are mine.

---

## Repo structure

Challenges are sorted into folders by difficulty. Every challenge has its own folder with the binary and a writeup:

```
rev-engineering-practice/
├── Easy/
│   └── <challenge-name>/
│       ├── <binary>
│       └── <Writeup>.md
├── Intermediate/
│   └── <challenge-name>/
│       ├── <binary>
│       └── <Writeup>.md
└── Hard/
    └── <challenge-name>/
        ├── <binary>
        └── <Writeup>.md
```

- **The binary** is the challenge itself: an executable you run, analyse and crack.
- **The writeup** (`.md`) is my full solution, step by step. It also lists the intended tool and how many easter eggs there are.

## Difficulty levels

| Level | What to expect |
|---|---|
| 🟢 **Easy** | One core idea. The secret can be found with basic tools and a bit of poking around. |
| 🟡 **Intermediate** | You have to read and understand the code's logic, not just spot a value. |
| 🔴 **Hard** | Several obstacles combined (for example anti-debugging or stripped binaries). Still meant for learning, not for experts only. |

Browse the folders to see which challenges are available so far.

## 🚩 Flags

Every binary hides exactly one flag in the format:

```
spoye{...}
```

Work out what the program checks and make it give you the flag.

## 🥚 Easter eggs

Each binary can also contain **easter eggs**: extra hidden behaviours that have nothing to do with the flag. They are optional and just for fun. The writeup for each challenge says how many there are.

## ⚠️ Spoilers

The `.md` files are **full solutions**. If you want to try a challenge yourself, only download the binary and don't open the writeup until you're done.

## How to run

The binaries are built for 64-bit Linux (x86-64) and made on a recent Ubuntu, so a recent distribution (for example Ubuntu 22.04+, Pop!_OS or Debian 12+) is recommended. The basic workflow is the same for every challenge:

```bash
# make the binary executable
chmod +x <binary>

# run it once to see what it does
./<binary>

# then analyse it with the tool the writeup recommends, for example:
gdb ./<binary>
```

If you're not sure about running unknown binaries, use a virtual machine.

## 🧰 Tools

Different challenges call for different tools, and each writeup names the **intended tool**. Common ones include:

- debuggers such as **GDB**
- command-line utilities such as `objdump`, `readelf`, `strings` and `file`
- **Python** for scripting and solving

More tools will show up as the repo grows.

---

Made for learning. Feel free to try the challenges and open an issue if something doesn't work.