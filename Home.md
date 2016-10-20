# Introduction

This "course" is based on an introductory course from the University of South-East Norway called "Microcontroller programming". The assignments in this Wiki are identical to the ones given to the students taking this course, and are meant to be worked on in supervised lab sessions after a corresponding lecture on the subject. In 2016, I was a student at the school and helped supervising these sessions. This repository started out as a simple way of showing the students a suggestion solution to these assignments AFTER they had tried to solve them themselves.

# Disclaimer

The names of each module's directory and code files are "UkeXX_OppgXX". This is Norwegian for "WeekXX_ExerciseXX". If I get around to changing these names, I'll remove this paragraph ;)

**To the students taking the actual course post-2016:** Don't fool yourselves by looking (or - even worse - copying) the code in this repository before making a decent attempt at solving the assignments yourselves.

**To others:** This isn't really a complete and thorough course (yet). But if I have the time and inclination, I will try to add enough information, links and other references so that it could work as a proper coding/Arduino primer. Until then, you can still benefit from this course by looking at the code and the assignment text next to each other. This isn't rocket science and it's wholly possible to understand how the simple code solves the given problem and how you could adapt it to create your own programs.

# Intended audience

People who want to learn to code in general, as well as people who specifically want to play around with the Arduino. Programming a PC is a bit different, but many of the building blocks are the same. Learning how to code using an Arduino can be especially gratifying because you're not just writing "Hello, World!" to a screen; you're using real buttons, switches, knobs, sensors etc to manipulate real hardware like LEDS, buzzers etc.

# About the code

The code contains suggested solutions - not _the_ solution. There may be others solutions which are just as good. Others may be worse whilst others may be better. Some of the solutions are what they are because they are written under the assumption that you haven't learnt stuff that you're going to learn in a later module yet. Some of the solutions could definitely be more elegant, but that usually increases complexity. If you already know how to write a better solution, then you're already past the level that is expected for the given assignment and can pat yourself on the back and move on to bigger tasks.

The Arduino software allows you to write pretty much standard C++, but most code looks like basic C. The name "C++" literally means "C with stuff added" so most things that work in C, work in C++ as well. Some people claim that if your goal is to learn C++ that you shouldn't risk picking up bad habits by learning C first. I feel that the word "shouldn't" is too strong and prefer to say: "Learn C on your way to C++ if you want, but be aware that good C isn't always good C++ and adapt accordingly".

The main difference between C and C++ is that C++ is an object-orientated language where you're continually looking for good and practical ways to hide your plumbing so you can focus on the bigger picture. Most sketches are too small and basic - especially when you're beginner - to waste time and potentially memory on "bigger picture"-techniques, so most of it will be plumbing anyway.