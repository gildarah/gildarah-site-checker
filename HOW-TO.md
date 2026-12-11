# How to use (draft, plain language)

1. Enter your website address.
2. Start the checker. It confirms what it can reach and says plainly
   what is missing, if anything.
3. Leave it running. Green means fast. Red means slow.
4. When slowness happens, the checker records the exact time, your
   domain, the cf-ray if present, the doorstep reading, and the outside
   reading.
5. Export the report. Send that file to your host. Ask them to match
   their records to the same UTC second and cf-ray.

Words used in reports:
- TTFB (time to first byte): how long before the site starts answering.
- Doorstep reading: timing taken on the server itself.
- Outside reading: timing taken the way a visitor reaches the site.
- cf-ray: Cloudflare's ID for one exact request.
- UTC: the shared clock hosts use in their records, so times match.
