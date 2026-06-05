# Vehicle Spotter's Log

## What is this?

A web application for vehicle enthusiasts to log and track sightings of vehicles they're interested in. Think plane spotters at an airfield perimeter, trainspotters, bus enthusiasts, ship watchers — anyone who gets a kick out of logging what they've seen and where. The core idea is a personal logbook that's always with you on your phone, so you can log a sighting in the moment, and then review and report on it later.



## Who is it for?

Hobbyist vehicle enthusiasts of all kinds. They're typically knowledgeable about their vehicles — a plane spotter can identify an aircraft by its registration and knows a Typhoon FGR4 from an F-35B, just as a trainspotter knows a Class 43 from a Class 66. They want a quick, friction-free way to log a sighting in the field, and a more leisurely way to browse and report at home. Both modes matter. The app should respect their expertise — don't over-explain vehicle types, trust them to know what they're logging.



## Phased approach

I want to build this in phases. I'm a sole developer working with AI assistance, so scope discipline matters.



**v0.1 — Local prototype / MVP**
Proves the core concept. Runs on localhost, no cloud services, no subscription model. Four things only:

1. Log an aircraft sighting — registration (e.g. ZK340), aircraft type (e.g. Typhoon FGR4), operator (e.g. RAF No. 11 Squadron), auto-captured GPS, optional notes. Done in under 15 seconds.
2. View sighting history — scrollable list, filterable by vehicle type, newest first.
3. Sighting detail view — full record, editable after the fact.
4. "Have I seen this before?" — enter a registration, see all previous sightings of that aircraft. Core feature, free to all users.

v0.1 supports all six vehicle types in the data model but the primary UX focus is aircraft spotting. No photos, no export, no reporting charts, no subscription tiers in v0.1.



**v1 — Production web app**
Full product, properly hosted, subscription model. Adds: managed authentication, cloud hosting, freemium subscription tier, advanced reporting (charts, location analysis, haulage reports), CSV/PDF export, photo storage per sighting, PWA installable to home screen, offline-capable operation.



**v2+**
Social features, wants/target list, external data integrations (live flight tracking, train running data), push notifications, native mobile apps.



## Vehicle types

The app needs to support multiple vehicle types, and crucially the identifying information differs between them:

* Aircraft — registration (e.g. ZK340), aircraft type, operator, flight number (optional)
* Trains — locomotive or unit number, operator, class/type, line/route
* Buses/coaches — fleet number, operator, route number, vehicle type/make
* Ships/boats — IMO number or vessel name (at least one required), flag, vessel type, port
* Classic/heritage cars — registration plate, make, model, year
* Other — a catch-all with free-form identifier for anything that doesn't fit

New vehicle types might be added over time, so the architecture should accommodate this without major surgery. Each type has its own set of relevant fields but there's a common core across all of them.



## Core sighting record

Every sighting should capture:

* Vehicle type
* Vehicle identifier (varies by type — see above)
* Date and time of sighting
* Location — GPS captured automatically, with the ability to type a place name or description (e.g. "RAF Coningsby perimeter" or "Platform 3, Leeds Station") as a fallback. At least one must be present.
* Optional notes/comments
* Optional photo(s) — v1 feature
* A tag or category field for the user's own organisation (e.g. "airshow", "holiday", "commute")



## Reporting

Users will want to know things like:

* Have I seen this vehicle before? (core, free to all users)
* My sighting history for a given vehicle type
* Sightings by location — where have I logged most sightings?
* Sightings over time — graphs/charts showing activity by month or year
* "Haulage" style reports for train enthusiasts — which locos have hauled what, mileage covered
* A simple export to CSV or PDF — v1 premium feature
* A "highlights" summary — first sighting, most seen vehicle, most active location



## Must be mobile friendly

This is non-negotiable. The whole point is logging in the field. The sighting entry form needs to work well on a phone with one hand — minimal typing, quick to complete. GPS should kick in automatically. The app should handle patchy signal gracefully — an airfield perimeter or railway embankment isn't always great for connectivity. For v0.1, online-only is acceptable as long as the architecture doesn't make offline impossible to add in v1. A PWA approach (installable from the browser, no app store) is right for v1.



## Accounts and data

Each user has their own account and their sightings are private by default. There might be a social angle in v2 but for v1 keep it personal. A user's data is always theirs — export should be available in v1 regardless of subscription tier.

For v0.1 a simple email and password login is sufficient. No external authentication provider needed at this stage.



## Nice to haves (v2+)

* Sharing individual sightings or lists publicly
* A "wants list" — vehicles the user is hunting for but hasn't seen yet
* Community features — who else has seen this vehicle?
* Integration with external data sources (real-time train running, flight tracking APIs)
* Notifications when a vehicle on your wants list is reported nearby



## Tech preferences

**v0.1**

* .NET 8 backend API (C#)
* SQL Server in a Docker container — Docker Compose to spin everything up locally
* React frontend — mobile-first, nothing too exotic
* JWT authentication — email and password, tokens issued by the API. No external auth provider for v0.1.
* Runs entirely on localhost



**All versions**

* REST API so a native mobile app could be added later if needed
* Mobile-first design
* The v0.1 architecture should grow into v1 without a rewrite — design with that in mind

