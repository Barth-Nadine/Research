---
title: "One program for the whole experiment day"
date: 2026-12-03
excerpt: "The University of Tokyo stopped supporting LabVIEW licenses, so I built a Python program, with the help of Claude, that brings our whole experiment day into one place."
header:
  video: 2026-12-03_Experiment_programautomated.mp4
tags:
  - lab-life
  - software
---

Until now we ran our experiments with the Graphtec logger software and LabVIEW programs. Then the University of Tokyo stopped supporting LabVIEW licenses, so with the help of Claude I built my own Python program that does everything the other programs did, all in one place.

## HallThrusterExperiment: my program for the whole experiment day

An experiment day is pretty busy. There's a long safety and setup checklist to get through, several data loggers to watch, the thrust stand to handle, and everything needs to be written down. We used to switch between different programs and copy or handwrite our Excel sheets. Now my program takes care of all of it in one place, from opening the chamber until the pumps are shut down.

### My experiment checklist

- It takes me through the day step by step and only shows the steps I need that day.
- If a value is outside its allowed range, it turns red, and timers help me with the cathode heater ramp and pump-down.
- I log pump status, maintenance, pressure and anything unusual along the way.
- Everything saves automatically, so I can continue an unfinished day later.

### Live data

- The live plot shows the measurements directly from our Graphtec data loggers. I can choose the time window and read every channel's value with the cursor.
- File names are created automatically from the operating point, and every sample is saved immediately.
- My program only starts and stops measurements. It never changes device settings or deletes files.

### Thrust stand

The thrust control and calibration open right inside the program, and the PID values and calibration results go straight into the daily record.

### Documentation

For each experiment day I get one formatted Excel file with the checklist, pressure log, events and thrust stand data. I can save the checklist to the experiment folder with one click, and anything not yet saved is saved automatically at 23:59.

### What I don't need anymore

- Copying an Excel checklist template by hand for every experiment day. Before that, our checklist was printed and filled in by hand. We only moved it to Excel this year, and now it has improved again inside my program.
- GL-Connection for recording the data loggers
- Separate LabVIEW programs for thrust control, calibration and logging, and naming files by hand

### A note on AI

I defined the requirements, the experiment workflow and all checklist content, and Claude Code, Anthropic's AI coding assistant, wrote large parts of the code from my specifications, under my review. I tested the program and use it at our experiment.

## See it in action

In this video you can see how much easier and faster this is compared with our old setup. The biggest gains for me are opening all the programs and especially saving the data. We run 5 to 12 experiments in one day, so this really adds up. And thanks to the automation, I have time to work on data analysis in the meantime.

{% include diary-video.html file="2026-12-03_Experiment_programautomated" %}
