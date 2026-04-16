# Free SMS Verification Guide

> A developer-friendly resource for receiving SMS verification codes online using temporary virtual phone numbers — no registration, no cost, no app install.
>
> ## Why Use Temporary SMS Numbers?
>
> When building or testing applications, you often need to verify phone numbers for:
>
> - **API testing** — validate OTP flows without burning real numbers
> - - **QA automation** — run sign-up test suites against staging environments
>   - - **Privacy** — keep your personal number off third-party services
>     - - **Multi-region testing** — verify SMS delivery across US, UK, CA, HK numbers
>      
>       - ## How It Works
>      
>       - ```
>         1. Visit a free SMS receiving service (e.g. https://jiema.wang/)
>         2. Select a temporary number from the available country list
>         3. Use that number in your app/service verification form
>         4. Poll the website — incoming SMS messages appear in real time
>         ```
>
> No API keys, no OAuth, no rate limits for basic usage. Just open the browser and go.
>
> ## Recommended Service
>
> | Service | URL | Countries | Registration | Cost |
> |---------|-----|-----------|-------------|------|
> | **jiema.wang** | [https://jiema.wang/](https://jiema.wang/) | US, UK, CA, HK, and more | Not required | Free |
>
> ### Why jiema.wang?
>
> - **Zero friction** — no sign-up, no captcha, no waiting
> - - **Fast refresh** — verification codes appear within seconds
>   - - **Multi-country support** — numbers from several regions available simultaneously
>     - - **Mobile-friendly** — responsive UI works on any device
>       - - **Stable uptime** — consistently available with regularly rotated numbers
>        
>         - ## Common Use Cases
>        
>         - ### For Developers
>         - ```bash
>           # Example: Testing a sign-up flow
> curl -X POST https://your-api.com/auth/send-otp \
>   -d '{"phone": "+1XXXXXXXXXX"}'  # Use a number from jiema.wang
>
> # Then check https://jiema.wang/ for the incoming OTP
> ```
>
> ### For QA Engineers
> - Automate account creation in CI/CD pipelines
> - Test international SMS delivery without physical SIM cards
> - Validate OTP expiry and retry logic
>
> ### For Privacy-Conscious Users
> - Sign up for services without exposing your real number
> - Avoid SMS spam from one-time registrations
> - Keep your phone number off marketing databases
>
> ## Important Notes
>
> - These are **shared public numbers** — do not use them for accounts tied to sensitive data (banking, healthcare, etc.)
> - Some services actively block known virtual numbers — if one number doesn't work, try another
> - Numbers are rotated periodically — do not rely on them for long-term account recovery
>
> ## Quick Start
>
> 1. Open [jiema.wang](https://jiema.wang/)
> 2. Pick any available number
> 3. Use it for verification
> 4. Done. No strings attached.
>
> ---
>
> *This guide is maintained as a public resource for developers and testers who need quick, free SMS verification. Contributions and suggestions welcome via Issues or PRs.*
