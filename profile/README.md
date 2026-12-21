# SGC Labs

Small, free Windows apps that help people in censored countries reach the open internet, and help
you understand your own connection.

## The apps

**Chappa'ai**: sets up a Tor relay on your PC and shows how it is doing, in plain words. A Windows
app: with it you can help people in censored countries reach the open internet without learning
Linux or Docker.<br>
*Status: pre-release (0.9). Not yet published as a download.*

**[MALP](https://github.com/sgc-labs/MALP)**: an internet speed monitor for Windows. It will show how fast your connection is running
and keep a record of outages, and when your internet plays up, it will tell you whether the problem
is at home (your Wi-Fi or router) or with your internet provider. It will run no speed tests. It
will count what your PC already sends and receives, and send small checks of its own only to the
routers between your PC and your provider, unless you pick a public server to check against.
(Rarely, when Cloudflare's server is just a step or two past your provider, one of those checks can
reach it.)<br>
*Status: just started, with no download yet.*

**[Puddle Jumper](https://github.com/sgc-labs/PuddleJumper)**: a small Windows app that runs a Snowflake proxy in the background, so anyone
can help censored users reach Tor without running a relay or opening ports on their router.<br>
*Status: pre-release, for testing. [0.9.1](https://github.com/sgc-labs/PuddleJumper/releases/tag/puddle-jumper-v0.9.1)
is out; 1.0.0 will be the first full release.*

## What you can expect

- **Free software.** Each app is, or will be, licensed under the GNU General Public License, version 3
  or later (GPL-3.0-or-later). The source of Puddle Jumper, MALP and the shared library is published
  here; Chappa'ai's will be when it is released.
- **No telemetry, no accounts.** The apps don't report how you use them, and there is nothing to
  sign up for.
- **Plain words.** Messages say what is happening and, when something is wrong, what to do next.
- **Accessibility.** Chappa'ai and Puddle Jumper follow Windows' high-contrast themes and keep their
  logos still when Windows' animation effects are off. Puddle Jumper also follows Windows' text size
  setting, and Chappa'ai offers colour-blind safe graph colours.

## Not affiliated

Chappa'ai and Puddle Jumper use software from the Tor Project, but SGC Labs is not affiliated
with or endorsed by the Tor Project. "Tor" is a trademark of The Tor Project, Inc.

The names nod to a television series. SGC Labs is an independent project and is not
affiliated with or endorsed by any television, film or entertainment franchise.
