# 1. Introduction
Cosabre is a systems language that targets the OBX line of integrated computer boards, which are used extensively in critical
applications such as managing power on spaceships.

## Target Hardware
Understanding this hardware is essential in order to grasp the fundamentals of the Cosabre ecosystem.
OBX boards are large integrated circuits with their CPUs, RAM, ROM, cooler and GPU all bolted and soldered.
The memory they can provide ranges anywhere from a few kilobytes in a stick to enough RAM to gulp a city's worth of yearly power in a single day.

One of the ROM chips always present on OBX boards is the Imports EPROM, where library binaries are stored. During development on a PC, make sure to include ONLY libraries that exist on your target device! Not all libraries exist on all devices, and many are exclusive to a single architecture or device. Some boards have unique hardware devices embedded in them that can be interfaced with.

OBX boards are, as such, inlined with compound power lines. This prevents USB killer devices and their derivatives from frying the board, and also means that a laptop plugged into the board will be instantly fried.

Of course, not everybody has one of these lying around, so official hardware emulators exist as libraries that you use on your personal PC to simulate the target hardware, for testing purposes. For release, you'd switch to the actual hardware library. Flag-based implementations are a language feature that will be of great help for this later on.

## Language Goals
The main objective of Cosabre is to take advantage of specialized hardware in order to provide security with maximum performance, while
at the same time avoiding looking like Minecraft enchantment table gibberish (looking at you C++).

Cosabre shifts the cognitive load away from bloat and towards conceptual aspects. Where C++ has decades of baggage that forces developers to memorize large swathes of near-arbitrary information, Cosabre aims to get devs thinking less about the differences between 'thread' and 'jthread', and more about ownership, safety, memory, and ergonomics. Not that C++ devs don't do those last things, it's just that Cosabre devs _only_ do those things, which means those things get a bigger share of brainpower.

The language uses C-style syntax, with curly braces and parentheses, but isn't afraid to leverage special syntax as well. This should help ease the largest amount possible of devs into Cosabre.

## Language Features
Cosabre has official modules for reflection (both compile-time only and runtime), cryptography, query syntax, I/O, advanced math, macros, hardware abstractions, inheritance, currying, networking and more.

> Next up: [2. Getting Started](getting_started)

<sup><sub>Why not Rust? Idk lmao, many boards can execute binaries from Rust, C, C++ and raw ASM. They totally would have worked too but that's no fun!</sub></sup>