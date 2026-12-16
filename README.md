# Bowling Alley Cats — playable demo

**Bowling alley cats is the name. Bowling cats in alley is the game.**

A dog bowls a curled-up cat down an alley lane at glass milk bottles.
Drag to line up, swipe up to bowl — swipe speed is power, direction is
angle, a curved finish hooks the cat. Full 10-frame game, regulation
scoring (perfect 300), real rigid-body physics with skid-hook-roll.

Play it: https://kjahnke1980.github.io/bowling-alley-cats-demo/

## What's in the demo

- **Venues** — Downtown Dive (road-work barricade backstop) and
  Neighborhood Lanes (old dumped couch backstop), both in alleys,
  with Uptown Bowl, City Club, and Park Avenue Alley on the roadmap.
- **Bowlers** — Buster the Bulldog, Pip the Wire Fox Terrier,
  Duke the Hound. Back-view walk-up, tail wag on pins, jump + two
  barks on a strike, head-up sad howl on a gutter.
- **Cat balls** — Cheddar, Pocket, and Mochi, regulation 8.5 in.
- **Pin Rats** — no pin setter here. Rats climb out of an open manhole
  at the end of the lane, collect fallen bottles, respot moved ones,
  and set the rack each frame.
- **Versus mode** — cumulative profile points unlock AI opponents:
  Shorty the Dachshund (1,500), Sarge the German Shepherd (3,000),
  Madame Fifi the Standard Poodle (4,500).
- **Random mouse chase** — truly random, odds re-drawn every bowl
  (between 1-in-55 and 1-in-103). The cat breaks off after the mouse.
  It's not random if it's every eight turns.

## Tech

Single-page HTML/JS canvas game. Physics: [cannon-es](https://github.com/pmndrs/cannon-es)
0.20.0 (MIT), vendored in `assets/cannon-es.js`. Original game logic
modeled on MIT-licensed references; no GPL code.

## Credits & licenses

Audio is real recordings, all CC0 (public domain):

- Ball roll — driftworks, "Bowling Ball.wav", Freesound 128969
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
opponents (dog catcher, dog whistle, can opener), all five venues.
Demo ships as HTML; production wraps for Google Play first
(Capacitor-style), native port only if it earns it.
