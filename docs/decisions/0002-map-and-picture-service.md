# 0002: Use free sources first, and Google Maps for the rest

- Status: accepted
- Date: 2026-12-31 (prices and rules checked on this date)

## Context

Stage 1 needs place search, pictures, opening hours and a map. Stage 2 needs travel
times, including public transit. The app is for the owner and a few companions, so
usage is low, but it should not produce surprise bills.

## Decision

| Need | Source |
| --- | --- |
| Tourist attractions: pictures, facts, coordinates | Wikimedia projects (Commons, Wikipedia, Wikidata, Wikivoyage) |
| Restaurants and small places | Google Maps Platform |
| Anything the free sources lack, such as opening hours | Google Maps Platform |
| Map and travel times | Google Maps Platform |
| Traveler reviews of attractions | A link that opens Tripadvisor, with none of its content in the app |

Look in the free sources first and call Google only for what is missing. Prototype
with Google's no-cost Maps Demo Key, which needs no billing account. Keep each
source's calls in its own part of the code so it can be replaced.

## Alternatives

| Service | Pictures | Opening hours | Transit | Free use | Main problem |
| --- | --- | --- | --- | --- | --- |
| Google | Yes | Yes | Yes (not checked in the pages read) | Monthly cap per feature, below | Strict storage rules |
| Geoapify + Wikimedia Commons | Commons, for places that have them | Yes, with gaps | Yes, one mode is approximated | 3,000 credits a day, no card | Gaps for restaurants and small places |
| Mapbox | Offered in Search Box; format not confirmed | Not confirmed | None found | 50,000 map loads and 100,000 directions a month | No transit; place results are for temporary use only |
| Foursquare | Yes, no free calls listed | Yes, price tier not confirmed | No, places only | 500 basic calls a month | Needs a separate map and routing service |
| Tripadvisor (Terra API) | Yes | Yes | No, places only | 1,000 items once, then from $0.015 each | Terms conflict with this app, below |

Geoapify could replace Google if avoiding a billing account matters more than
coverage of restaurants and small places.

The owner suggested Tripadvisor for attractions. Its terms (updated 2026-06-16)
conflict with this app, so its content is not used:

- No AI use, apart from internal, non-commercial testing (3.1.2)
- No combining its content with other content (3.4.2(f))
- No showing similar content from elsewhere (3.4.5)
- No product that competes with Tripadvisor's own (3.4.4(e))
- Only its location ID may be stored

A separate signed agreement with Tripadvisor could change this.

## Google prices (USD)

| Feature | Free per month | Then, per 1,000 |
| --- | --- | --- |
| Map views | 10,000 | $7 |
| Place search (Pro) | 5,000 | $32 |
| Place details with hours or ratings | 1,000 | $20 |
| Pictures | 1,000 | $7 |
| Routes (Essentials) | 10,000 | $5 |
| Travel time between many places (Essentials) | 10,000 | $5 |

Only Google pictures count toward the cap. If 15 of 40 cards need one, each full load
uses 15 picture calls, so the free cap covers about 66 full loads a month.

## Consequences

Rules for Wikimedia content:

- Check each picture's license, and show its creator and license.
- Text and facts can be given to the AI to write the reasons to visit. Link to the
  article used.

Rules for Google content:

- Save only Google's place ID permanently. Coordinates can be kept for up to 30 days.
  Fetch names, hours and pictures again when they are shown.
- Show Google place data only on a Google map.
- Show the Google Maps credit and each photographer's credit.
- Do not feed Google place data to the AI to write the reasons to visit. For places
  found only on Google, show Google's own details instead.

To control cost:

- Load one picture per card, and load more only when a card is opened.
- Request hours only when a card is opened or an itinerary is built.
- Set daily limits and a budget alert before enabling billing.

## Not confirmed

- How many attractions at a given destination have good Wikimedia pictures. Test this
  with a real trip first.
- The exact license terms for Wikipedia and Wikivoyage text, which were not read.
- Whether the demo key covers pictures and travel times between many places.
- Whether production billing requires a card, and the exact rule for storing pictures.
- Whether transit routes cost the same as the basic route price.
- Terms differ in the European Economic Area.
- No 2027 price change was found, but prices should be checked again before billing
  is enabled.

## Sources

- https://developers.google.com/maps/billing-and-pricing/pricing
- https://developers.google.com/maps/documentation/places/web-service/policies
- https://developers.google.com/maps/documentation/places/web-service/place-photos
- https://developers.google.com/maps/documentation/places/web-service/data-fields
- https://cloud.google.com/maps-platform/terms/maps-service-terms
- https://www.mapbox.com/pricing.md
- https://docs.mapbox.com/api/search/search-box/
- https://docs.mapbox.com/api/navigation/directions/
- https://foursquare.com/pricing/
- https://www.geoapify.com/pricing
- https://apidocs.geoapify.com/docs/place-details/
- https://apidocs.geoapify.com/docs/routing/
- https://commons.wikimedia.org/wiki/Commons:Reusing_content_outside_Wikimedia
- https://docs.terra.tripadvisor.com/docs/api-master-terms
- https://docs.terra.tripadvisor.com/docs/usage-based-pricing.md
- https://docs.terra.tripadvisor.com/docs/caching-policy.md
