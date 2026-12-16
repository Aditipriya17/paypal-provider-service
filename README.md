# PayPal Provider Service

A Spring Boot prototype of a payment-provider service. It gets an OAuth 2.0 access token from the PayPal sandbox and exposes an order endpoint.

## Status

| Part | State |
|---|---|
| OAuth client-credentials token request | Implemented |
| In-memory token reuse | Implemented, without expiry handling |
| `POST /v1/paypal/order` | Returns a sample order; the PayPal Create Order call is not connected yet |

## Tech stack

Java 17 · Spring Boot 3.1 · RestTemplate · Gson · ModelMapper · Lombok · Maven

## Configuration

Set your PayPal **sandbox** credentials in `application-local.properties`, and never commit real values:

```properties
paypal.clientid=YOUR_CLIENT_ID
paypal.clientsecret=YOUR_CLIENT_SECRET
paypal.outh.url=https://api-m.sandbox.paypal.com/v1/oauth2/token
```

## Run locally

```bash
mvn spring-boot:run
```

## Next steps

- [ ] Call the PayPal Create Order and Capture Order APIs
- [ ] Refresh tokens on expiry
- [ ] Add timeouts, error responses, idempotency and tests

## Contact

Aditi Priya · [aditipriya@myyahoo.com](mailto:aditipriya@myyahoo.com)
