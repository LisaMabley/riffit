# Riffit design brief, part 3: the design direction we've imagined

Riffit is a fashion app where people post looks and others post their own versions, called riffs. This part covers the visual direction imagined so far. Some of it is a decision, and some of it is just a starting point.

## Touchstones: for attitude, not imitation

- BUST Magazine
- Miranda July's Somebody app
- Wet Leg
- The Linda Lindas
- Lola Young

The design shouldn't look like any of these. They're here for their attitude: independent, funny, confident, unpolished on purpose, and a little rebellious, without trying to be cool. Whatever Riffit takes from them, it shouldn't box the app into one fashion subculture. A thrifted cardigan, a suit, a hijab, a drag look, and a wheelchair-user's going-out outfit should all feel at home.

## Already decided

**People's photos are the star.**
- In the feed, photos are full width at their natural height, cropped only at the bottom if taller than 2:3 portrait. They're never forced square.
- On the post itself, photos are never cropped.
- The first photo of a post is its **cover**, a deliberate nod to a magazine cover. It has a small "Cover" label while someone is putting a post together.

**Riffs are the main event.**
- "Riff on this" is the action that matters most on a post.
- The "riffed from @someone" credit appears on every riff, and an original shows its riffs together, so a chain of inspiration is easy to see and follow.
- The **riff count** is the only public number, and it's hidden at zero. Nothing else shows a count: no likes, followers, or applause totals.
- When an original can't be shown, a neutral placeholder card reads "Original not available." It should look calm and unremarkable, never like an error or a punishment.

**Celebrations.**
- A person's first riff can get a full-screen celebration, such as confetti. Later riffs get something subtler, perhaps with a haptic tap.
- One idea is an animated connection between the original and the new riff, so the celebration credits both.
- Vary the celebrations so they don't get stale, and allow occasional surprises.
- Respect Reduce Motion, and let people avoid effects they don't want.

**Labels and badges.**
- AI-generated images get a small AI icon in one corner everywhere they appear: feed, post, and "riffed from" previews.
- Posts where every photo has a description get a "described" badge.

**Code of conduct.** One screen with large type, very little text, and a friendly "I'm in" button. It should feel more like a welcome than terms of service.

**Accessibility is part of the design, not an add-on.** Screen readers, Reduce Motion, readable contrast, and never relying on color alone.

## Practical constraints

- It's a phone app first (iOS and Android, built with React Native and Expo), with a web version later. Designs should feel at home on a phone and respect each platform's conventions where people expect them.
- The current app has three tabs: Feed, New post, and Profile. A notifications bell comes later.
- No screen should depend on a feature the app doesn't have: no following, no direct messages, no shopping links, no video.
