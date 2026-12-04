# SGC Labs

Small, free Windows apps that help people in censored countries reach the open internet, and help
you understand your own connection.

## The apps

**Chappa'ai**: a one-click Tor relay for Windows. It sets up a relay on your PC, keeps it healthy and
shows what it is doing in plain words, so you can help people reach the open internet without
learning Linux or Docker.<br>
*Status: pre-release (0.9). Not yet published as a download.*

**MALP**: a connection monitor for Windows. It will tell you whether a problem is at home (your
Wi-Fi or router) or with your provider: every 3 seconds it will time your router and a router that
is usually your provider's, and it will keep a record of outages. It will run no speed tests. It will
send nothing to outside servers except the routers it measures, unless you choose a public one. The
one exception: if Cloudflare's 1.1.1.1 is so close that a probe reaches it, that probe will get
there, and later probes will stop a router short of where it answered until you join a network with
a different router.<br>
*Status: just started as an app of its own, with no download yet. Its connection quality and outage
record already work in the optional network meter inside Chappa'ai.*

**Puddle Jumper**: a small Windows app that will run a Snowflake proxy in the background, so anyone
can help censored users reach Tor without running a relay or opening ports on their router.<br>
*Status: early development. Not released, and no download yet.*

## How we build them

- **Free software.** Each app is, or will be, licensed under the GNU General Public License, version 3
  or later (GPL-3.0-or-later). Its source will be published here when it is released.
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
