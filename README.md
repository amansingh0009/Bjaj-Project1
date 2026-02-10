# BFHL API

Run locally:

1. Set optional env vars:

- `OFFICIAL_EMAIL` - your Chitkara email to be returned in responses
- `GEMINI_API_KEY` - Google Gemini API key (optional, required for AI requests)

2. Build and run:

```powershell
mvn -f bfhl-api\pom.xml clean package
java -jar bfhl-api\target\bfhl-api-0.0.1-SNAPSHOT.jar
```

Endpoints:

- `GET /health` - returns is_success and official_email
- `POST /bfhl` - body must contain exactly one of the keys: `fibonacci` (int), `prime` (int array), `lcm` (int array), `hcf` (int array), `AI` (string)

Responses follow the required JSON structures.
