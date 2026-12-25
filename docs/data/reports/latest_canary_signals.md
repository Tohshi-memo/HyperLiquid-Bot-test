# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T06:07:55.797890+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0038` n `13`; crypto_alt avg `0.1006` n `240`; crypto_major avg `0.1031` n `8`; equity avg `0.0555` n `198`; fx avg `-0.0013` n `6`; index avg `0.0032` n `27`; metal avg `0.0` n `21`; unknown avg `0.0218` n `1330`
- 1h: commodity avg `0.0042` n `13`; crypto_alt avg `0.3027` n `240`; crypto_major avg `0.4575` n `8`; equity avg `-0.0025` n `198`; fx avg `0.0053` n `6`; index avg `-0.0109` n `27`; metal avg `0.0012` n `21`; unknown avg `2.4046` n `1326`
- 4h: commodity avg `-0.0427` n `13`; crypto_alt avg `0.2131` n `240`; crypto_major avg `0.272` n `8`; equity avg `-0.1745` n `198`; fx avg `0.007` n `6`; index avg `-0.0164` n `27`; metal avg `0.0052` n `21`; unknown avg `1.4238` n `1318`
- 24h: commodity avg `-0.422` n `13`; crypto_alt avg `2.2661` n `240`; crypto_major avg `2.4541` n `8`; equity avg `0.6172` n `198`; fx avg `0.0402` n `6`; index avg `-0.0128` n `27`; metal avg `-0.0349` n `21`; unknown avg `0.4456` n `1114`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1347`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1136`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0953`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0794`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0778`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0754`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0676`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0664`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.063`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0577`, n `668`, weak_sample_signal
