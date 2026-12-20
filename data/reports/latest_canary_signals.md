# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T20:07:31.543078+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0276` n `13`; crypto_alt avg `0.1554` n `240`; crypto_major avg `0.0973` n `8`; equity avg `0.0571` n `170`; fx avg `0.0047` n `6`; index avg `0.0035` n `27`; metal avg `0.0074` n `21`; unknown avg `0.5784` n `1261`
- 1h: commodity avg `-0.0261` n `13`; crypto_alt avg `-0.0093` n `240`; crypto_major avg `0.0698` n `8`; equity avg `0.1616` n `170`; fx avg `0.0064` n `6`; index avg `0.0113` n `27`; metal avg `0.0137` n `21`; unknown avg `0.5597` n `1253`
- 4h: commodity avg `-0.0361` n `13`; crypto_alt avg `0.6498` n `240`; crypto_major avg `1.0959` n `8`; equity avg `0.353` n `170`; fx avg `0.0104` n `6`; index avg `0.0227` n `27`; metal avg `0.0307` n `21`; unknown avg `20.1253` n `1221`
- 24h: commodity avg `0.0104` n `13`; crypto_alt avg `-0.218` n `240`; crypto_major avg `0.4835` n `8`; equity avg `-0.1439` n `170`; fx avg `0.0091` n `6`; index avg `-0.0048` n `27`; metal avg `0.0108` n `21`; unknown avg `-0.2311` n `1000`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0819`, n `669`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0741`, n `669`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0699`, n `669`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0672`, n `669`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0629`, n `669`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0569`, n `669`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0566`, n `669`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0557`, n `669`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0542`, n `669`, weak_sample_signal
- news_risk_score -> unknown_forward_1h_return_pct: corr `0.0516`, n `669`, weak_sample_signal
