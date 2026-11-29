# Coral Tracker: roadmap

## Status

**Planning.** Coral Tracker works today inside the main FunDive application, with its
tables (`coral_surveys`, `coral_survey_colonies`) in each shop's own database (see [data-model.md](data-model.md)).
No code or data has moved to this repository yet.

## The move to a central database

Each shop keeps its own FunDive and its own operational data (bookings,
payments, identity and health records). Coral Tracker moves out of the shop databases
into one central database that every FunDive deployment reads from and
contributes to, so records from every participating shop form one shared
record.

Planned pieces, in this repository:

1. **Schema and migrations** for the central database.
2. **An API** that FunDive deployments submit to and read from. A shop that
   turns Coral Tracker on in `fundive.config.ts` connects to it; a shop that leaves it
   off is not connected at all.
3. **Moderation**, so every record is reviewed before it is published.
4. **Open-data exports** of the approved, de-identified record, with a
   persistent identifier.
5. **Carrying existing records across** from the shops' databases, with their
   review state, with each shop's agreement.

## Open design questions

- How shops' own dive sites link to the central dive-site catalog in
  [Ocean Data](https://github.com/fundive/ocean-data).
- Contributor identity: whether a diver contributes through their shop, or has
  one identity across shops.
- Moderation: whether each shop's staff review their own divers'
  contributions, or a central team does.
- Data license for published records (CC BY 4.0 proposed).

## Self-hosted AI (planned, not built)

FunDive plans a self-hosted AI feature (its Facet 1): a diver describes a dive
by voice, and open-weight speech-recognition and language models running on the
dive shop's own GPU sort each detail into the record it belongs to, including
Coral Tracker records, for the diver to confirm. No audio or personal data goes to an
outside AI service. It is not built yet; when it is, records it drafts go
through the same submission and review as any other.

## Hosting

The central database will be run by the FunDive project. Fun Divers Taiwan,
the Taipei dive shop that field-tests FunDive, has agreed to cover its hosting
costs. The hosting account is to be held by the project, with the shop as the
paying party. Fun Divers Taiwan owns no part of the project and no copyright in
it or its data.
