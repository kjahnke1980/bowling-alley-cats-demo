# Bowling Alley Cats — playable demo

**Bowling alley cats is the name. Bowling cats in alley is the game.**

A dog bowls a curled-up cat down an alley lane at glass milk bottles.
Two moves: tap or drag the dog to line up, then flick up behind the
foul line to bowl — flick speed is power, direction is angle, a
curved finish hooks the cat, and your thumb never covers the lane. Full 10-frame game, regulation
scoring (perfect 300), real rigid-body physics with skid-hook-roll.

Play it: https://kjahnke1980.github.io/bowling-alley-cats-demo/

## What's in the demo

- **Venues** — five alleys, picked on the menu: Downtown Dive and
  Neighborhood Lanes play from the start, then Uptown Bowl (500 profile
  points), City Club (8,000), and Park Avenue Alley (10,000). Every
  venue has its own intruder who runs the dog off the lane. This is a
  demo, so tapping any shaded dog or alley opens it anyway.
- **Bowlers** — six dogs in one roster. Buster the Bulldog, Pip the Wire
  Fox Terrier, and Duke the Hound start open; Shorty, Sarge, and Madame
  Fifi unlock with cumulative profile points. Back-view walk-up, tail wag
  on pins, jump + two barks on a strike, a full turkey spin on three in a
  row, head-up sad howl on a gutter.
- **Cat balls** — Cheddar, Pocket, and Mochi, regulation 8.5 in. The points keep climbing past Park Avenue, toward something the game won't name.
- **Pin Rats** — no pin setter here. Rats climb out of an open manhole
  at the end of the lane, collect fallen bottles, respot moved ones,
  and set the rack each frame.
- **Single Player or VS Mode** — pick the mode on the menu. In VS, every
  unlocked dog can bowl either side, you or the AI opponent. Shorty the
  Dachshund (1,500), Sarge the German Shepherd (3,000), and Madame Fifi
  the Standard Poodle (4,500) stay locked until unlocked, then open up as
  playable bowlers and opponents at once.
- **Halftime** — The Pin Rats put on a show down on the lane after frame
  five, and the scoreboard keeps one line per bowler: frames 1–5, then
  6–10 once the show ends.
- **Random mouse chase** — truly random, odds re-drawn every bowl
  (between 1-in-55 and 1-in-103). The cat breaks off after the mouse.
  It's not random if it's every eight turns.

## Tech

Single-page HTML/JS canvas game. Physics: [cannon-es](https://github.com/pmndrs/cannon-es)
0.20.0 (MIT), vendored in `assets/cannon-es.js`. Original game logic
modeled on MIT-licensed references; no GPL code.

## Credits & licenses

Audio is real recordings, all CC0 (public domain):

- Rolling rumble is synthesized in the game, not a recording
- Pin crash — SieuAmThanh, "Bowling Strike", Freesound 514385
- Dog howl — Jace, "Dog single howl", Freesound 155322
- Dog bark — Sadiquecat, "Dog bark 2", Freesound 850823

## AI disclosure

Art in this demo is AI-generated, directed and approved frame-by-frame
by the creator. Production art will likewise be AI-generated under the
creator's direction, disclosed per store policy (Steam / Google Play /
Kickstarter AI-content declarations answered Yes).

## Roadmap (publisher version)

Player-vs-player, tournaments, cat food/comfort upgrades (fatten and
pamper your cats for better hook), purchasable power-downs against
opponents (dog catcher, dog whistle, can opener, catnip spill, squeaky
toy, The Pin Rats unionizing), more venues.
Demo ships as HTML; production wraps for Google Play first
(Capacitor-style), native port only if it earns it.

There is no public APK download. The demo plays in a phone browser at
the link above; an APK can be built on request for a specific submission.
