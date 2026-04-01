# Aadhaar Masking API Deployment Notes

This project can be deployed as a containerized FastAPI service for a bank-facing masking workflow.

## Recommended hosting

- AWS Mumbai or Hyderabad
- Azure Central India or South India

## App-level security included

- API key header support via `x-api-key`
- Max upload size limit via `MAX_UPLOAD_MB`
- Docs disabled in production by default
- Reduced internal error leakage
- Health endpoint at `/health`

## Container run example

```bash
docker build -t masking-api .
docker run -p 7860:7860 --env-file .env masking-api
```

## Minimum cloud controls still required

- Private subnet or private ingress only
- TLS 1.2+ at load balancer or API gateway
- Secret storage in cloud secret manager, not in source code
- WAF and rate limiting
- Encryption at rest for logs and disks
- Centralized audit logging
- Vulnerability scanning for the container image
- India-region deployment if data residency is required
- Formal retention and deletion policy for uploaded images
- DPA / outsourcing review with the bank and legal team

## Aadhaar handling note

- The app returns masked Aadhaar and masked VID in `x-data`
- Do not store raw uploads or OCR output unless the bank explicitly requires it
- Review QR handling carefully if QR payloads contain personal data

## Example request

```bash
curl -X POST "http://127.0.0.1:7860/v1/aadhaar/process" \
  -H "x-api-key: replace-with-a-long-random-secret" \
  -F "file=@sample.jpg" \
  --output masked.jpg
```

## Important compliance note

This setup helps with secure deployment, but it does not by itself certify compliance with RBI, UIDAI, DPDP Act, CERT-In directions, or a bank's internal security policy. A production rollout still needs cloud/network hardening, logging policy review, legal review, and security testing.
