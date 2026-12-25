# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T10:37:31.106832+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0033` n `13`; crypto_alt avg `0.4518` n `240`; crypto_major avg `0.6147` n `8`; equity avg `0.0612` n `198`; fx avg `0.0033` n `6`; index avg `0.0087` n `27`; metal avg `0.0025` n `21`; unknown avg `1.7883` n `1366`
- 1h: commodity avg `-0.0075` n `13`; crypto_alt avg `0.6195` n `240`; crypto_major avg `0.8917` n `8`; equity avg `0.1279` n `198`; fx avg `-0.0138` n `6`; index avg `0.0183` n `27`; metal avg `0.0065` n `21`; unknown avg `1.184` n `1350`
- 4h: commodity avg `-0.0139` n `13`; crypto_alt avg `1.0852` n `240`; crypto_major avg `1.2151` n `8`; equity avg `-0.0333` n `198`; fx avg `-0.0077` n `6`; index avg `-0.0136` n `27`; metal avg `0.0204` n `21`; unknown avg `18.2704` n `1294`
- 24h: commodity avg `-0.4106` n `13`; crypto_alt avg `2.1609` n `240`; crypto_major avg `2.7846` n `8`; equity avg `0.2272` n `198`; fx avg `0.0309` n `6`; index avg `-0.0088` n `27`; metal avg `-0.0158` n `21`; unknown avg `1.6579` n `1116`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1307`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0918`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0844`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0802`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0759`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0696`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `0.0654`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0652`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0641`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0606`, n `668`, weak_sample_signal
