# Satellite Arc

**See thousands of satellites circle the Earth, then fly out to the solar system.**

Your browser works out where each satellite is, second by second. Switch views to see the planets and more than 86,000 real asteroids and comets.
It is free, and you don't need to sign up.

### [▶ Open the map](https://satellite-arc.itsmigu.com/)

Most of the interface is in Chinese. The built-in guide is also in English.

**English** · [繁體中文](README.zh-TW.md) · [Report a problem](https://github.com/ianlkl11234s/satellite-arc/issues)

[![Satellites around the Earth, with a ring of high-orbit satellites](docs/images/earth.jpg)](https://satellite-arc.itsmigu.com/)

## Four ways in

| Page | What you see |
|---|---|
| [Earth](https://satellite-arc.itsmigu.com/) | Satellites in orbit, launch sites and upcoming launches |
| Solar System | Planets, asteroids and comets. Open the map, then select **Solar System** at the top right |
| [Story](https://satellite-arc.itsmigu.com/#story) | What Starlink did in one week of spring 2026, told as you scroll |
| [Dashboard](https://satellite-arc.itsmigu.com/#dashboard) | Starlink orbit changes in that same week, in charts |

![The planets' orbits, with asteroids shown as colored dots](docs/images/solar-system.jpg)

## What you can do

- **Pick a satellite**: see who runs it, what it does and when it launched. Then let the camera follow it.
- **Filter**: by purpose, country or satellite system.
- **Move through time**: drag the timeline 12 hours either way, or speed it up to 600x.
- **Check launches**: see recent and upcoming launches, and fly to the launch site.
- **Find orbit changes**: see which satellites moved, and compare the orbit before and after.
- **Visit a planet or comet**: select it to fly there and read about it.

## Before you use it

- **Starlink is hidden at first.** The map loads about 18,500 satellites, but starts with about 4,000 so that it is easier to read. Turn on Starlink, debris and others in the settings.
- **Positions are calculated.** They come from published orbit data, and get less accurate as that data ages.
- **Sizes and distances are not to scale.** Planets and high orbits are adjusted so that you can see them.
- **The asteroid belt is a sample.** It shows 40,000 of the many known asteroids there.

Don't use this site for tracking or safety decisions.

## Where the data comes from

| Data | Source |
|---|---|
| Satellite orbits | Space-Track |
| Satellite owners and purposes | UCS Satellite Database |
| Launches and launch sites | Launch Library 2 (The Space Devs) |
| Asteroids and comets | NASA JPL Small-Body Database |
| Earth at night | NASA Black Marble |
| Planet images | Solar System Scope (CC BY 4.0) |

## How it works

- **Only a quarter of the satellites are calculated in each frame.** The full orbit formula (SGP4) is slow for this many objects. The rest keep moving in a straight line from their last known speed, until their turn comes. See [`GlobeScene.ts`](src/globe/GlobeScene.ts).
- **Height is squeezed on purpose.** At true scale, low satellites would touch the globe and high ones would be far off the screen. We use the square root of the height, so both fit. See [`coordinates.ts`](src/globe/coordinates.ts).
- **Bad results are removed.** Old orbit data can send a satellite flying off into space. The site drops positions and speeds that can't be real.
- **The Solar System is calculated in your browser.** After the orbit data loads, the site solves Kepler's equation for each small body and draws smooth movement between the results. See [`SolarSystemScene.ts`](src/solarsystem/SolarSystemScene.ts).

## Run it on your computer

You need [Node.js](https://nodejs.org) 22 or later. Satellites, launches and asteroids come from a Supabase database that we don't share. **Without your own database, the map will have no satellites.** If you just want to look around, use the [live site](https://satellite-arc.itsmigu.com/).

```bash
git clone --depth 1 https://github.com/ianlkl11234s/satellite-arc.git
cd satellite-arc
npm ci
cp .env.example .env
npm run dev
```

Put your database address and public key in `.env`.

Built with React, TypeScript, Vite, Three.js and satellite.js. For how we calculate orbits, database tables and performance, see the [technical guide](docs/TECHNICAL.md) (in Chinese).

## License

The code uses the [MIT License](LICENSE). You are free to use and change it.

**The MIT License does not cover the data or the planet images.** Each source sets its own terms.

---

A personal project by Migu. Say hello on [Threads](https://www.threads.com/@ianlkl1314).
