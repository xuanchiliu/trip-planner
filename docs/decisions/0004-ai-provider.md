# 0004: Make the AI model swappable, starting with Claude

- Status: accepted
- Date: 2026-12-31 (prices checked on this date)

## Context

AI suggests attractions, writes reasons to visit from free articles, explains each
day's arrangement and suggests local dishes. Replies must come back in a fixed format
the app can read. Usage is low.

## Decision

The owner must be able to swap the model. Start with Claude Opus 5.6 as the default.

- The provider and model are set in `.env.local`, never written into feature code.
  Changing between models from a supported provider means changing that setting and
  restarting the app.
- Features call the app's own functions, such as "suggest attractions" or "write
  reasons to visit". They never call a provider directly.
- Each provider has one small adapter that turns those requests into its own format.
  Build only the Claude adapter first. Adding OpenAI or Gemini means adding one
  adapter, with no feature changes.
- Every reply is checked against the app's own format, whichever model wrote it.
- Each saved suggestion records the model that wrote it, so results can be compared.
- Tests use a fake adapter, so they cost nothing and pass or fail the same way with
  any model.

This comparison was written by Claude, which is made by Anthropic, one of the
providers compared. Output quality was not tested, so the choice rests on price and
documented features only.

## Alternatives

Prices are USD per million tokens. The estimate assumes 40 attractions, 60,000 tokens
of article text in and 15,000 tokens out. It is arithmetic, not a measurement.

| Model | In | Out | Estimate per trip |
| --- | --- | --- | --- |
| Claude Opus 5.6 | $4.00 | $20.00 | $0.54 |
| Claude Sonnet 5.6 | $2.00 | $10.00 | $0.27 |
| Claude Haiku 5.5 | $0.10 | $0.50 | $0.01 |
| OpenAI gpt-6.2-sol | $2.00 | $10.00 | $0.27 |
| OpenAI gpt-6-luna | $0.10 | $0.50 | $0.01 |
| Gemini 3.8 Flash (from 2027-01-01) | $1.50 | $7.50 | $0.20 |
| Gemini 3.5 Flash-Lite | $0.30 | $2.50 | $0.06 |

- Gemini is the only one of the three that lists a free tier, on its Flash models.
  Google uses free-tier content to improve its products.
- Claude has no free tier. The minimum credit purchase is $5.

## Consequences

- The owner needs a Claude Console account, separate from claude.ai, with credits.
- Claude supports replies in a fixed format. The app must still check each reply and
  handle refused or incomplete ones.
- Claude Opus 5.6 requires 30-day data retention. Do not send booking details or
  companions' names.
- Save generated reasons so they are not paid for twice.
- Try the cheaper models on a real destination before settling on one.

## Not confirmed

- How OpenAI and Gemini handle fixed-format replies, which was not checked.

## Sources

- https://platform.claude.com/docs/en/about-claude/pricing
- https://platform.claude.com/docs/en/build-with-claude/structured-outputs
- https://developers.openai.com/api/docs/pricing
- https://aistudio.google.com/docs/pricing
