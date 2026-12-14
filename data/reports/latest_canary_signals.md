# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T01:52:31.506556+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0105` n `13`; crypto_alt avg `-0.1674` n `240`; crypto_major avg `-0.3326` n `8`; equity avg `-0.2932` n `169`; fx avg `-0.025` n `6`; index avg `-0.0273` n `27`; metal avg `-0.0728` n `21`; unknown avg `0.3975` n `1273`
- 1h: commodity avg `-0.009` n `13`; crypto_alt avg `-0.0193` n `240`; crypto_major avg `-0.6314` n `8`; equity avg `-0.4907` n `169`; fx avg `-0.0317` n `6`; index avg `-0.0372` n `27`; metal avg `-0.2667` n `21`; unknown avg `0.8962` n `1257`
- 4h: commodity avg `0.1198` n `13`; crypto_alt avg `-0.0272` n `240`; crypto_major avg `-0.7377` n `8`; equity avg `-0.5961` n `169`; fx avg `-0.1023` n `6`; index avg `-0.0173` n `27`; metal avg `-0.2322` n `21`; unknown avg `0.3848` n `1203`
- 24h: commodity avg `0.129` n `13`; crypto_alt avg `-0.1679` n `240`; crypto_major avg `-0.0164` n `8`; equity avg `-0.3574` n `169`; fx avg `-0.0901` n `6`; index avg `0.0113` n `27`; metal avg `-0.2095` n `21`; unknown avg `0.4145` n `1038`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1523`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1472`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1326`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1142`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1083`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.106`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1051`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0999`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.095`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.095`, n `668`, weak_sample_signal
