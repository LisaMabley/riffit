# Riffit design brief, part 1: the app

Riffit (a working name) is a mobile app for fashion and personal style, built around **riffs**. Someone posts a look: an outfit or a styling idea. Think of each post as a challenge or a dare to others to match this vibe/energy. Others respond by posting their own versions of it -- or even taking the idea a step further, and those versions are called riffs. Riffs can inspire more riffs, so one look can branch into a whole family of interpretations. That network of ideas is the heart of the app. The point isn't who has the best outfit. It's what people make when they inspire each other.

**Who it's for:** adults (18 and over) in the US who enjoy getting dressed, across all bodies, genders, budgets, identities, abilities, modesty needs, and style aesthetics. It starts as an invite-only beta for a small group of friends.

**Platforms:** iOS and Android first. A web version with the same features comes later.

## What people do

- **Post a look.** One to six photos, plus optional text and tags. Before posting, people can reorder the photos. The first one is the "cover," the photo the feed shows. The app asks for a short description of each photo for people using screen readers. It's optional.
- **Riff on a look.** Every post has a "Riff on this" action. A riff links back to exactly one original and credits it ("riffed from @maya"). An original shows all of its riffs together, and riffs can be riffed on in turn, forming branching chains. Publishing a riff triggers a small celebration that credits both the original and the new riff. A person's first riff gets a bigger one.
- **Browse the feed.** Newest first by default, with originals and riffs mixed together. People can sort by "most riffed on" and filter by tags (show posts with these tags, hide posts with those).
- **Respond.** Comments, with one level of replies. **Applause** is a private cheer: the creator sees who applauded, and nobody sees a count. **Favorite** saves a post or profile for yourself. Nobody is ever told about it, and it never shows up anywhere public.
- **Tag.** Public tags are added by the owner to their own posts and profile. Private tags can be added by anyone to any post or profile, and only the person who added them can see them, like a personal filing system.
- **Get notified.** An in-app list: someone riffed on your post, commented, or replied. Applause arrives batched once a day, with names rather than a number ("Maya and 4 others applauded your look").
- **Have a profile.** Your posts, plus a private "Saved" view of your favorites. Which other profile fields to include (pronouns, bio, links) is still undecided.
- **Stay safe.** Anyone can report posts, comments, and profiles, and block people. Everyone agrees to a short code of conduct when they join. AI-generated images are allowed when they're labeled, image by image, and people can choose to hide them.

## Rules that shape the screens

- **The riff count is the only public number.** It appears on every post card and is hidden when it's zero. There are no like counts, follower counts, or follower lists. Nobody follows anybody.
- **Riffs outlive their original.** If the original is deleted or can't be shown, the riff still shows a neutral placeholder card where the credit was: "Original not available." It never says why.
- **Photos are never forced square.** In the feed, a photo is full width at its natural height, cropped only at the bottom if it's taller than 2:3 portrait. On the post itself, photos are never cropped.
- **AI-generated images** carry a small AI icon in one corner wherever they appear.
- **Posts where every photo has a description** show a "described" badge.
- **Words:** "riff" (_Riff on this_, _12 riffs_, _riffed from @maya_), "favorite" (never "bookmark"), and "applause."

## The main screens

1. **Splash / welcome screen** because this screen has less utility, it's main purpose is to set the tone and vibe of the app. Consider this an opportunity for colored backgrounds, animatons, and more adventurous design ideas than are practical for the rest of the app. 
2. **Feed:** post cards (cover photo, who posted it, "riffed from" credit if it's a riff, riff count), with sort and tag filters.
3. **Post:** examples should have just 1 or maybe 2 photos, text, tags, the "riffed from" credit, a link to the riffs it inspired, comments, and the actions: Riff on this, applaud, favorite, comment.
4. **New post / new riff form:** pick and reorder photos, choose the cover, describe photos, write text, add tags, and (for a riff) show the original being riffed on.
5. **Profile:** someone's posts and maybe a brief bio or social links.
6. **Code of conduct:** one screen during sign-up, with large type, very little text, and a friendly "I'm in" button.
