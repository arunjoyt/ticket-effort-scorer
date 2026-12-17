# Ticket Effort Scorer

Support teams measure customer effort with surveys, but survey results arrive after the ticket is closed. This project estimates customer effort while the ticket is still open, and measures whether those estimates agree with human judgment.

An LLM scorer reads a ticket and its history, and gives an effort score with a short reason. An evaluation compares the scores with labeled tickets and with a simple count-only baseline.

## Status

The specification is approved. No code exists yet.

## Documents

- [`SPEC.md`](SPEC.md): what the scorer and the evaluation do.
- [`ADAPTING.md`](ADAPTING.md): draft steps to try the scorer on a real team's past tickets.

## Data

All tickets in this project are synthetic. All names, companies and details are invented.

## License

MIT. See [`LICENSE`](LICENSE).
