# 1. Introduction
Cosabre is a systems language that targets the OBX line of integrated computer boards, which are used extensively in critical
applications such as managing power on spaceships.

## Target Hardware
Understanding this hardware is essential in order to grasp the fundamentals of the Cosabre ecosystem.
OBX boards are large integrated circuits with their CPUs, RAM, ROM, cooler and GPU all bolted and soldered.
The memory they can provide ranges anywhere from a few kilobytes in a stick to enough RAM to gulp a city's worth of yearly power in a single day.

OBX boards are, as such, inlined with compound power lines. This prevents USB killer devices and their derivatives from frying the board, and also means that a laptop plugged into the board will be instantly fried.

## Language Goals
The main objective of Cosabre is to take advantage of specialized hardware in order to provide security with maximum performance, while
at the same time avoiding looking like Enchantment Table language (looking at you C++).

Cosabre shifts the cognitive load away from bloat and towards conceptual aspects. In theory, anyone _could_ pick up Cosabre, but actually understanding it is a different story.

The language uses C-style syntax, with curly braces and parentheses, but isn't afraid to leverage special syntax as well. This should help ease the largest amount possible of devs into Cosabre.

> Next up: [2. Getting Started](getting_started)