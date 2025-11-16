# AutoFix (Lightweight Demo)

Small, interview-friendly demo of AutoFix: Self-Healing CI/CD (Lightweight version).

## What this repo contains
- Minimal Spring Boot app with endpoints:
  - GET /health -> returns simple health text.
  - GET /status -> returns system status message.
  - POST /analyze -> accepts a JSON failure log and simulates analysis + automatic fix.

- Jenkinsfile (demo) that shows how CI would notify AutoFix on failure.
- Dockerfile to containerize the app.
