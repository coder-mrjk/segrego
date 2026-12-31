<p align="center"><picture><source media="(max-width: 640px)" srcset="assets/banner-phone.svg"><img src="assets/banner.svg" width="100%" alt="SegreGo by SegroSense. The robot that comes to your door and sorts your waste."></picture></p>

<p align="center">
  <img src="https://img.shields.io/badge/one_decision-41_ms-00806b?style=for-the-badge&labelColor=00332e" alt="One decision in 41 milliseconds">
  <img src="https://img.shields.io/badge/AI-on_the_robot-1f6feb?style=for-the-badge&labelColor=00332e" alt="The AI runs on the robot">
  <img src="https://img.shields.io/badge/accuracy-85.3%25-b45309?style=for-the-badge&labelColor=00332e" alt="85.3 percent accuracy">
  <img src="https://img.shields.io/badge/status-working_prototype-c2185b?style=for-the-badge&labelColor=00332e" alt="Working prototype">
</p>

Most waste gets mixed at home, and after that it is hard to recycle. **SegreGo comes to the door, looks at each item, weighs it and drops it into the right bin.** The household collects points for it.

<p align="center"><img src="assets/robot.webp" width="420" alt="The SegreGo prototype: a red and black robot with a face, a touch display, and three bins for biodegradable, non-biodegradable and hazardous waste"></p>

## One visit, six steps

1. **It arrives.** Sensors stop the robot when somebody stands in front of it, and it says hello.
2. **You tap your card.** Each household has one.
3. **You put in one item.**
4. **The AI decides:** biodegradable, non-biodegradable, hazardous, or not waste at all.
5. **It weighs and sorts.** Flaps lead the item into its bin. The whole cycle takes about 12 seconds.
6. **You get points.** See them in [SegreView](https://github.com/coder-mrjk/segreview) and spin for a reward.

## What is inside

Five units work together on one Wi-Fi, without the internet.

| Unit | Board | Job |
|---|---|---|
| Brain | Arduino UNO R4 WiFi | Runs each visit: card reader, scale, flaps, touch display |
| Eyes and voice | Arduino UNO Q | Camera, AI model, spoken messages |
| Movement | Arduino UNO R4 WiFi | Four motors, and stops if it loses the Brain |
| Face and position | ESP32 | Animated face, GPS on a live map |
| SegreView | Your browser | Points, history and rewards |

## How good is the AI?

Measured with 4,141 pictures it hadn't learned from, with the small version of the model that runs on the robot.

| Kind of waste | How much of it is found |
|---|---|
| Biodegradable | 92% |
| Hazardous | 86% |
| Non-biodegradable | 83% |
| Not waste | 69% |

"Not waste" is still the hardest. More pictures of it are the next step. The robot only sorts when it is at least 75% sure, three pictures in a row.

## Awards in 2026

- **Grand Finalist**, OLL × Techfest Robotics Championship, IIT Bombay
- **Sustainability Impact Award**, Bangalore STEM Best Practice Innovation Exhibition

## Next

- Teach the AI with many more pictures
- A first trial with two households
- Paving blocks from the waste that can't rot

## About

SegreGo is made by **SegroSense**, a student-founded startup in Tamil Nadu, India, founded by [Jai Karthick T.S](https://github.com/coder-mrjk). Built with a teammate. The prototype cost about ₹24,000.

Questions, a school or a town that wants to see it? Write to segrosense@gmail.com.

© 2026 SegroSense. All rights reserved. The code is not public.
