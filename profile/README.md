# SGC Labs

Small, free Windows apps that help people in censored countries reach the open internet, and help
you understand your own connection.

## The apps

**Chappa'ai**: a one-click Tor relay for Windows. It sets up a relay on your PC, keeps it healthy and
shows what it is doing in plain words, so you can help people reach the open internet without
learning Linux or Docker.<br>
*Status: pre-release (0.9). Not yet published as a download.*

**MALP**: a connection monitor for Windows. When your internet plays up, it will tell you whether
the problem is at home (your Wi-Fi or router) or with your internet provider, and it will keep a
record of outages. It will run no speed tests. It will check only the routers between your PC and
your provider, unless you pick a public server to check against. (Rarely, when Cloudflare's server
is just a step or two past your provider, one of those checks can reach it.)<br>
*Status: just started as an app of its own, with no download yet. Its connection quality and outage
record already work in the optional network meter inside Chappa'ai.*

**Puddle Jumper**: a small Windows app that runs a Snowflake proxy in the background, so anyone
can help censored users reach Tor without running a relay or opening ports on their router.<br>
*Status: beta. [0.8.0 beta](https://github.com/sgc-labs/PuddleJumper/releases/tag/puddle-jumper-v0.8.0-beta)
is out for testing; the first full release (0.9) is on its way.*

## How we build them

- **Free software.** Each app is, or will be, licensed under the GNU General Public License, version 3
  or later (GPL-3.0-or-later). Puddle Jumper's source and the shared library's are published here;
the other apps' will be when they are released.
- **No telemetry, no accounts.** The apps don't report how you use them, and there is nothing to
  sign up for.
- **Plain words.** Messages say what is happening and, when something is wrong, what to do next.
- **Accessibility.** Chappa'ai follows Windows' high-contrast themes, offers a colour-blind safe
  palette and keeps its logo still when Windows' animation effects are off.

## Not affiliated

Chappa'ai and Puddle Jumper use software from the Tor Project, but SGC Labs is not affiliated
with or endorsed by the Tor Project. "Tor" is a trademark of The Tor Project, Inc.

The names nod to a television series. SGC Labs is an independent project and is not
affiliated with or endorsed by any television, film or entertainment franchise.
