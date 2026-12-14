# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T11:52:29.883100+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0755` n `13`; crypto_alt avg `-0.1422` n `240`; crypto_major avg `0.0421` n `8`; equity avg `0.0981` n `169`; fx avg `-0.0165` n `6`; index avg `0.0167` n `27`; metal avg `-0.0021` n `21`; unknown avg `0.0093` n `1275`
- 1h: commodity avg `-0.1001` n `13`; crypto_alt avg `-0.1033` n `240`; crypto_major avg `0.0763` n `8`; equity avg `0.369` n `169`; fx avg `-0.0497` n `6`; index avg `0.0434` n `27`; metal avg `0.111` n `21`; unknown avg `0.0411` n `1263`
- 4h: commodity avg `-0.0288` n `13`; crypto_alt avg `-0.5897` n `240`; crypto_major avg `-0.6388` n `8`; equity avg `-0.197` n `169`; fx avg `0.0354` n `6`; index avg `-0.0248` n `27`; metal avg `-0.1402` n `21`; unknown avg `460.2998` n `1063`
- 24h: commodity avg `0.1665` n `13`; crypto_alt avg `-0.497` n `240`; crypto_major avg `-0.6197` n `8`; equity avg `-0.5614` n `169`; fx avg `-0.0183` n `6`; index avg `-0.0307` n `27`; metal avg `-0.5171` n `21`; unknown avg `-0.0732` n `1004`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1673`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1147`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1124`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1122`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1111`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1026`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1023`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0964`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0901`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0783`, n `668`, weak_sample_signal
