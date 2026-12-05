# Trackmania AI Design Document

| Field | Description |
| ---- | ---- |
| Author | Isaac Hamm |
| Date Created | 12/5/2026 |
| Stage | Draft | 
| Notes | Created with assistance from Tanner Day |

## Summary
Goal: Build a generalizable Trackmania AI model that can complete multiple tracks rather than just a single track.

Most existing Trackmania AI is trained on a single track/problem rather than being made generalizable. Our goal is to make it generalizable enough to be able to regularly complete new tracks without additional intensive training.

## Technical Notes

Types of reinforcement learning:
- Curriculum learning
    - Possible path: Find checkpoints, Complete all checkpoints, Find Finish, Do it fast, etc.
- Continuous learning
    - Can it do a zero-shot task?
        - Zero-shotting, it should be able to finish a task. But to “learn” a track, a multi-shot is okay
        - Zero-shotting is interesting if you give it the entire map beforehand, but it doesn’t “develop skills” that way.
        - Multi-shotting it blind would be impressive because it can use skills to “figure out” the task

Data possibilities:
- Can pull from Youtube/Switch TM online (video input)
- Can pull from TMX (records) and run it on a TM game with accelerometer and visual input mod (visual/game input)
- Can train from nothing, just using the game and rewarding certain things

Data from the game we give to it:
- Inputs
- Visuals
- Distance from Checkpoints/Finish?
- Car data (pitch/yaw, XYZ, speed, position, gear, tire data, etc.)

Interesting questions:
- Can we get it to identify a track type (tech vs full speed) and adjust its play to match?
    - The dream is to make it generalizable enough to solve any track type, but even just getting to complete tracks in <10 attempts in a reasonable time would be very impressive
    - If it can’t do multi-track, focusing on one track type and getting it to regularly finish them would still be impressive (e.g., nascar or full speed would probably be good ones, because they’re more simple and straightforward)
- Can we get it to do something non-intuitive like a bug slide, ice slide, nosebug, speed slide
    - Much harder: Can we get it to complete a kacky track
