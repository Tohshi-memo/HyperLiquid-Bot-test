# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T00:37:31.559957+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-1.7352` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.3761` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0145` n `13`; crypto_alt avg `0.0429` n `240`; crypto_major avg `-0.1142` n `8`; equity avg `0.0002` n `170`; fx avg `-0.038` n `6`; index avg `-0.0053` n `27`; metal avg `0.0376` n `21`; unknown avg `1.2098` n `1289`
- 1h: commodity avg `0.018` n `13`; crypto_alt avg `-0.1063` n `240`; crypto_major avg `-0.2127` n `8`; equity avg `-0.1455` n `170`; fx avg `-0.0305` n `6`; index avg `-0.0364` n `27`; metal avg `0.1508` n `21`; unknown avg `0.5459` n `1251`
- 4h: commodity avg `-0.0379` n `13`; crypto_alt avg `-1.4064` n `240`; crypto_major avg `-1.4058` n `8`; equity avg `-0.2341` n `170`; fx avg `-0.0762` n `6`; index avg `-0.0297` n `27`; metal avg `0.3294` n `21`; unknown avg `223.0306` n `1087`
- 24h: commodity avg `-0.0617` n `13`; crypto_alt avg `-2.7015` n `240`; crypto_major avg `-1.4427` n `8`; equity avg `-0.4089` n `170`; fx avg `-0.0762` n `6`; index avg `-0.0253` n `27`; metal avg `0.3292` n `21`; unknown avg `1.1054` n `1000`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1027`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0827`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0825`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.077`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0728`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0683`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0673`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0638`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0599`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0558`, n `668`, weak_sample_signal
