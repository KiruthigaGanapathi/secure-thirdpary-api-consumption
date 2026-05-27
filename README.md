# Secure Third-Party API Consumption

This project demonstrates secure third-party API integration using JSONPlaceholder.

## What is implemented

- Secure configuration via environment variables (no hardcoded secrets)
- Token and API key propagation in outbound requests
- Connection and read timeout enforcement
- Retry policy with exponential backoff for transient failures
- Explicit error wrapping for network errors, bad status codes, and malformed payloads
- Unit tests with mocked external API calls (no live dependency)

## Stack

- Python 3.13+
- requests + urllib3 Retry
- python-dotenv
- pytest + responses

## Setup

1. Create and activate a virtual environment.
2. Install dependencies:

   pip install -r requirements-dev.txt

3. Copy .env.example to .env and provide real values for secrets.

## Environment variables

- THIRD_PARTY_BASE_URL: third-party endpoint root
- THIRD_PARTY_TIMEOUT_SECONDS: timeout for each request
- THIRD_PARTY_MAX_RETRIES: retry attempts for transient failures
- THIRD_PARTY_BACKOFF_FACTOR: exponential backoff multiplier
- THIRD_PARTY_API_KEY: API key secret (stored securely)
- THIRD_PARTY_BEARER_TOKEN: token secret (stored securely)

## Run

python -m src.main

## Run tests

pytest -q

## Integration flow

1. `load_settings` loads and validates secure runtime configuration.
2. `SecureThirdPartyClient` builds a hardened requests session with:
   - headers for API key and bearer token
   - retry adapter on both http and https
   - request timeout on every call
3. `JsonPlaceholderService` performs endpoint-specific access and validates response shape.
4. Errors are raised as domain-specific exceptions from `src/exceptions.py`.

## Security considerations

- Secrets are never committed and are expected in environment variables or secret vault injection.
- Request timeouts prevent hung connections and resource exhaustion.
- Retries are limited and only target transient status codes (429/5xx).
- Upstream failures are surfaced with controlled error messages.
- Response payload validation limits unsafe assumptions from external data.

## Optional production hardening

- Inject secrets from Azure Key Vault, AWS Secrets Manager, or HashiCorp Vault.
- Add structured logging with secret redaction.
- Add circuit breaker logic for prolonged provider outages.
- Add mTLS or request signing when provider supports it.
"# secure-thirdpary-api-consumption" 
