# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T22:37:36.604182+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.48` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0075` n `13`; crypto_alt avg `0.1776` n `240`; crypto_major avg `0.0267` n `8`; equity avg `-0.043` n `206`; fx avg `-0.0012` n `6`; index avg `-0.007` n `27`; metal avg `-0.0021` n `21`; unknown avg `-0.1717` n `1398`
- 1h: commodity avg `0.0509` n `13`; crypto_alt avg `0.1045` n `240`; crypto_major avg `-0.1856` n `8`; equity avg `-0.0633` n `206`; fx avg `-0.005` n `6`; index avg `-0.0069` n `27`; metal avg `-0.0091` n `21`; unknown avg `0.1603` n `1352`
- 4h: commodity avg `0.0654` n `13`; crypto_alt avg `0.4423` n `240`; crypto_major avg `0.2032` n `8`; equity avg `0.379` n `206`; fx avg `0.0273` n `6`; index avg `0.03` n `27`; metal avg `0.0435` n `21`; unknown avg `0.8684` n `1176`
- 24h: commodity avg `-0.7552` n `13`; crypto_alt avg `-1.9677` n `240`; crypto_major avg `-1.7777` n `8`; equity avg `-1.0343` n `206`; fx avg `0.0722` n `6`; index avg `-0.0603` n `27`; metal avg `-0.4156` n `21`; unknown avg `12.3409` n `933`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1266`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1145`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.113`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1054`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1031`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0952`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.095`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0949`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0864`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0844`, n `668`, weak_sample_signal
