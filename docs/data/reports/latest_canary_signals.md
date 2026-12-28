# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T21:37:28.240265+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.72` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0212` n `13`; crypto_alt avg `-0.1055` n `240`; crypto_major avg `-0.161` n `8`; equity avg `-0.0238` n `206`; fx avg `0.0033` n `6`; index avg `-0.0072` n `27`; metal avg `-0.0214` n `21`; unknown avg `0.0044` n `1366`
- 1h: commodity avg `-0.0936` n `13`; crypto_alt avg `0.14` n `240`; crypto_major avg `0.2058` n `8`; equity avg `0.0697` n `206`; fx avg `0.0096` n `6`; index avg `0.0027` n `27`; metal avg `-0.0167` n `21`; unknown avg `0.6914` n `1200`
- 4h: commodity avg `0.0695` n `13`; crypto_alt avg `0.5519` n `240`; crypto_major avg `0.4101` n `8`; equity avg `0.7027` n `206`; fx avg `0.0273` n `6`; index avg `0.0655` n `27`; metal avg `0.08` n `21`; unknown avg `1.1992` n `1182`
- 24h: commodity avg `-0.8573` n `13`; crypto_alt avg `-2.5063` n `240`; crypto_major avg `-1.7296` n `8`; equity avg `-0.9926` n `206`; fx avg `0.0645` n `6`; index avg `-0.0493` n `27`; metal avg `-0.4358` n `21`; unknown avg `11.5121` n `931`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1343`, n `669`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1184`, n `669`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1128`, n `669`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1075`, n `669`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1054`, n `669`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1033`, n `669`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1018`, n `669`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0984`, n `669`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0969`, n `669`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0967`, n `669`, weak_sample_signal
