# VIZARCE AI Orchestration Flow

Mule 4 demo application for the VIZARCE connector (`vizarce-connector` **1.2.0**).

## Endpoints

| Path | Operation | Required input |
|------|-----------|----------------|
| `POST /orchestrate` | compose-song + build-artist-dna (Circuit Breaker, Salesforce write) | see README |
| `POST /demo/generate-lyrics` | Generate Lyrics | `concept`, `genreTag` |
| `POST /demo/generate-structure` | Generate Structure | `concept` |
| `POST /demo/quick-generate` | Quick Generate | `description` |
| `POST /demo/congratulation-song` | Generate Congratulation Song | `name`, `occasion` (optional: `relationship`, `traits`, `people`, `memories`, `wishes`) |

`quick-generate` and `congratulation-song` make **two paid VIZARCE calls per request**:
interpretation, then `generate-lyrics` fed with the interpreted `concept` and `genreTag`
(`language` is forwarded only if it is one of English, Ukrainian, Bilingual (EN/UA),
Spanish, French, Polish; otherwise it is omitted). They return the interpreted parameters
plus `lyrics`, `lyricsLength` and
`note: "stage 1+2: genre/vocal/bass are preset ids, not tag text; compose is not chained"`. Compose is not connected.

## Demo error mapping

Body: `{"status":"FAILED","errorCode":"<code>","message":"<text>"}`

| Error | HTTP |
|-------|------|
| Missing/blank required field (`BAD_REQUEST`) | 400 |
| `VIZARCE:RATE_LIMITED` | 429 |
| `VIZARCE:CONNECTIVITY` | 504 |
| `VIZARCE:API_ERROR`, `VIZARCE:INVALID_RESPONSE` | 502 |
| anything else | 500 |
