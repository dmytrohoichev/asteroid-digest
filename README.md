# Asteroid Digest 🌍☄️

Fetches public NASA data on asteroids passing near Earth and turns it into a short digest formatted for a Telegram channel (in Ukrainian).

## How it works
1. Requests near-Earth asteroid data from the NASA NeoWs API using a personal API key
2. Handles failures: timeouts, invalid key, malformed dates, empty responses
3. Extracts the relevant fields into a pandas table: date, name, maximum diameter, NASA's "potentially hazardous" flag, miss distance and velocity
4. Computes distances in Moon distances in code, so the model doesn't do the math
5. Generates the digest with an LLM (Groq, gpt-oss-120b)
6. Saves results to `asteroids.csv` and `digest.md`

## Reliability
- Error handling for failed requests; error messages never print the API key
- API keys stored in `.env`, excluded from the repository
- Numbers are calculated in code, not by the model

## Known limitations
- **The text reads as AI-generated:** no hook for Telegram and no lively structure
- **The model doesn't fully follow instructions:** it can mix up distances and speeds (e.g. calling the nearest asteroid the fastest) and invent facts that are not in the data
- **Size comparisons are limited:** only three reference objects, which are not very engaging

## Next steps
- Add relevant space images for each post
- Define a fixed post structure for the model to follow
- Expand the library of verified facts and size comparisons the model can use

## How to run
1. `python -m pip install -r requirements.txt`
2. Copy `.env.example` to `.env` and add your NASA and Groq keys
3. Run all cells in `asteroid_digest.ipynb`