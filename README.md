# WalletSwap

WalletSwap is a marketplace concept for buying and selling unused gift-card balances. A seller lists a card, a buyer pays less than the face value, and the platform verifies the balance before the sale completes.

The hard part is trust. Buyers fear an empty or wrong balance, and sellers fear fraud. Our research pointed the same way: in a survey of 18 people, 13 said they would use the service and 8 named fraud or a wrong balance as their main fear. Only 1 cared most about fees.

## Ruby, the verification agent

Ruby is an AI agent that checks a listed card before it can be sold. It reads the card details, chooses which checks to run, and hands the case to a human when the data it needs is not accessible.

One rule came out of building it: deterministic steps stay in regular software. Fee calculation is the clear example. On a $44 sale at 5%, about $0.62 remains after clearing costs, so the fee math has to be exact and auditable, not generated.

## What is in this repository

- `supabase/` - Supabase local configuration for the backend
- Verification checklist work that cut median handling time from 8 to 5 minutes in testing

## Status

Prototype. By November 2026 the waitlist had 387 email signups and 128 profiles, with no completed paid transaction yet.

## Team

Built by Ruth Schnarch with Nicoleta Dicusar and Snigdha Dubey (Team Andromeda, Tetr).
