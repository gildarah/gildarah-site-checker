# Gildarah Site Checker (working name)

A free, open-source tool that helps a website owner check whether slowness
sits in their own service or on the road into it.

It records, with timestamps:
- how fast the site answers from the server itself (the doorstep reading)
- how fast the site answers from outside (the visitor reading)
- the Cloudflare ray ID (cf-ray) when present, so a host or Cloudflare can
  find the exact request in their own records

## What it proves, and what it does not

It proves timing: when a request was made, how long the first byte took,
and whether the server answered quickly at its own doorstep while outside
readings were slow.

It does not prove which network hop caused slowness, and it does not prove
intent by any provider. Records are evidence for a conversation with a
host, not a verdict on their own.

## Who it is for

Any website owner, developer or not, who has been told to buy more server
resources for slowness and wants records before spending money.

## Status

Documentation draft, December 11, 2026. Public build not yet released.
The internal Gildarah checker this is based on is in daily use.

## Maker

Built by Gildarah. Copyright notice and license ship with the code.
No tracking, no phoning home, no data leaves the owner's machine unless
the owner chooses to send a report.
