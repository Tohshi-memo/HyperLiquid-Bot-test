# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T06:52:35.278250+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.55` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0035` n `13`; crypto_alt avg `-0.0328` n `240`; crypto_major avg `-0.0669` n `8`; equity avg `-0.0586` n `206`; fx avg `0.0008` n `6`; index avg `-0.0056` n `27`; metal avg `-0.0028` n `21`; unknown avg `1.4448` n `1408`
- 1h: commodity avg `-0.0511` n `13`; crypto_alt avg `-0.048` n `240`; crypto_major avg `-0.1684` n `8`; equity avg `-0.0207` n `206`; fx avg `0.0089` n `6`; index avg `0.0143` n `27`; metal avg `0.0686` n `21`; unknown avg `0.0978` n `1366`
- 4h: commodity avg `-0.0439` n `13`; crypto_alt avg `0.2565` n `240`; crypto_major avg `0.1611` n `8`; equity avg `0.1552` n `206`; fx avg `-0.037` n `6`; index avg `0.0233` n `27`; metal avg `0.1673` n `21`; unknown avg `2.8955` n `1328`
- 24h: commodity avg `-0.3638` n `13`; crypto_alt avg `0.8503` n `240`; crypto_major avg `0.7045` n `8`; equity avg `1.2403` n `206`; fx avg `-0.0611` n `6`; index avg `0.1591` n `27`; metal avg `0.2168` n `21`; unknown avg `140.9279` n `932`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1403`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1272`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1227`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.121`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1201`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1105`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0976`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0892`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0882`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.086`, n `668`, weak_sample_signal
