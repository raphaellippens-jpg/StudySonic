# StudySonic — public edition

Upload every file in this ZIP directly to the root of the `StudySonic` repository.

The archive displays every release from V0.1 through V1.9. Releases at or below the centrally configured public boundary are launchable; releases above it remain visible but are crossed out and locked for StudySonic+ users. The boundary version itself belongs to normal StudySonic. The default fallback is V1.

V1.6, V1.7 and V1.8 are retained and remain reachable; their source pages carry bug warnings.

The site reads the boundary using the public Supabase RPC `get_public_boundary()`. The database must have the small boundary migration applied separately; no SQL, Edge Function source, service-role key, or other backend source is included in this website ZIP. Configure `PLUS_URL` in `public-config.js` after the StudySonic+ Pages URL is known.

ZIP structure and JavaScript syntax were checked. Live Supabase and GitHub Pages behaviour were not tested.
