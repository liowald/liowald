I wanted to know how many tokens Qwen should draft at a time on my 3090, so [I tried a few settings](https://github.com/sudoingX/qwen38-mtp/pull/87). On one very predictable JSON prompt, I got 34 tokens a second with speculative decoding off and 84.4 with four draft tokens. Same output, byte for byte.

I also [fixed a bug in PhotoCraft](https://github.com/storytold/photocraft/pull/1228) where the GPU got blamed for a crash before the app had even touched it. All you had to do was start PhotoCraft on Linux without a display.
