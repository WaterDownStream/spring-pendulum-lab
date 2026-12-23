# Astrophysics labs

These two browser projects extend the [mechanics lab](../README.md) from motion under gravity to stellar physics. The HTML, CSS, and JavaScript here match the public sites. Both keep your progress in the browser.

## Cosmic Ladder

[Open the orbit lab](https://cosmic-ladder-annany.waterdownstream.chatgpt.site/#lab) · [Browse the code](cosmic-ladder)

Move the radius slider from 1 AU to 4 AU around a star with the mass of the Sun. The orbit is four times as wide, but a year takes eight times as long. Watch the speed readout drop by half. The [JavaScript](cosmic-ladder/app.js) calculates the period in Earth days and the speed in kilometres per second.

## Astrophysics Fieldnotes

[Open the lessons](https://astrophysics-fieldnotes.waterdownstream.chatgpt.site) · [Browse the code](astrophysics-fieldnotes)

Why can a star heat up as it loses energy? Start with the virial theorem, change the model parameters, then try deriving the result. The nine lessons also cover radiative transfer, stellar structure, degenerate matter, accretion, gravitational waves, cosmic expansion, Jeans instability, and black-hole orbits.

## Run both locally

From the root of this repository, run the following command with Python 3.

```sh
python3 -m http.server 3000 --bind 127.0.0.1 --directory labs
```

Open [Cosmic Ladder](http://127.0.0.1:3000/cosmic-ladder/) or [Astrophysics Fieldnotes](http://127.0.0.1:3000/astrophysics-fieldnotes/). No build step or account is required.
