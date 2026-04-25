# Hackabull2026-Clearpath
# OpenSight (working title)

## Brainstorm — [DATE] — [HACKATHON NAME]

### The idea
Wearable AI navigation assistant for the visually impaired.
User wears a RealSense D455 depth camera mounted on their chest/shoulder.
Camera feeds real-time depth + RGB data into a Raspberry Pi 4.
AI describes the environment and navigation cues through bluetooth earbuds (AirPods).
Goal: let a blind or visually impaired person navigate an unfamiliar space independently.

### The demo
Put it on. Close my eyes. Walk through a room.
Audience watches me navigate safely guided only by audio descriptions.

### Why this matters
Blind and visually impaired people lose independence navigating unfamiliar spaces.
Current solutions (canes, guide dogs) don't describe the environment — they just detect obstacles.
This gives context: "step down in 3 feet", "door on your left", "person approaching".

### Hardware inventory being used
- RealSense D455 (depth + RGB vision)
- Raspberry Pi 4 (main compute)
- ROS2 (sensor pipeline)
- 3D printed mount (PLA)
- AirPods / bluetooth audio output

### Open questions
- What AI/vision model for scene description?
- How do we get latency under 1 second?
- What exactly does it say and when?
