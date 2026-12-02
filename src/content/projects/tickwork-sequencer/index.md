---
title: 'Tickwork Sequencer'
description: 'Harmonic MIDI step sequencer for iPad, iPhone and Mac, with an AUv3 MIDI plugin included. In public beta on TestFlight.'
date: 2026-12-02
category: 'Music'
tags: ['midi', 'sequencer', 'auv3', 'swift', 'swiftui', 'apple']
demoUrl: 'https://redrats-ch.github.io/tickwork/'
emoji: '🎹'
featured: false
---

Tickwork Sequencer is a harmonic MIDI step sequencer for iPad, iPhone and Mac. Steps store scale degrees, not pitches: change a chord and the bass, pad, arp and two leads move with it, out to your synths, drum machines and DAW.

**Status:** public beta on TestFlight, with limited places. It requires iPadOS 18 or macOS 15.

## Features

- Five tracks: BASS, PAD, ARP, LEAD1 and LEAD2.
- 16 patterns, with up to 64 steps per track.
- 69 chord progression presets, plus a Random option.
- 16 CC lanes with 12 shapes.
- A standalone app with a virtual MIDI port and an internal synth (90 presets, 11 drum kits).
- An AUv3 plugin that sends MIDI only, for hosts such as AUM and Drambo.

## How it is built

The musical core, `TickworkCore`, is plain Swift with no Apple imports beyond Foundation, and is tested with `swift test`. The SwiftUI interface is shared by the app and the plugin. The browser prototype works as an executable spec for the native port. The full story is in [Building Tickwork](/blog/building-tickwork-harmonic-sequencer), and you can try the core idea in the browser with [Tickwork Light](/projects/tickwork-light).

## Try it

Visit the [Tickwork website](https://redrats-ch.github.io/tickwork/) for the manual and features, or [join the beta on TestFlight](https://testflight.apple.com/join/pySWksqC).
