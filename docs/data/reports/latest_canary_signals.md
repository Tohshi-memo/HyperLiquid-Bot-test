# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T07:52:28.193982+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0052` n `13`; crypto_alt avg `-0.0529` n `239`; crypto_major avg `-0.1761` n `8`; equity avg `-0.0973` n `168`; fx avg `0.0111` n `6`; index avg `-0.0112` n `27`; metal avg `-0.0166` n `20`; unknown avg `0.669` n `1266`
- 1h: commodity avg `0.0004` n `13`; crypto_alt avg `-0.1097` n `239`; crypto_major avg `-0.0561` n `8`; equity avg `-0.1226` n `168`; fx avg `0.0153` n `6`; index avg `-0.0154` n `27`; metal avg `-0.0175` n `20`; unknown avg `39.5521` n `1260`
- 4h: commodity avg `-0.0257` n `13`; crypto_alt avg `-0.3956` n `239`; crypto_major avg `0.1755` n `8`; equity avg `0.1198` n `168`; fx avg `0.0019` n `6`; index avg `0.0224` n `27`; metal avg `-0.0155` n `20`; unknown avg `0.2012` n `1220`
- 24h: commodity avg `0.0673` n `13`; crypto_alt avg `-2.2591` n `239`; crypto_major avg `-0.6901` n `8`; equity avg `0.4527` n `168`; fx avg `0.0119` n `6`; index avg `0.067` n `27`; metal avg `0.0194` n `20`; unknown avg `333.053` n `1059`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1612`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.14`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1349`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1287`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.084`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0738`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0696`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0617`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.06`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0575`, n `668`, weak_sample_signal
