# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T07:07:33.462076+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0182` n `13`; crypto_alt avg `0.0778` n `240`; crypto_major avg `0.1271` n `8`; equity avg `-0.0061` n `198`; fx avg `-0.0003` n `6`; index avg `-0.0097` n `27`; metal avg `0.0045` n `21`; unknown avg `0.1485` n `1344`
- 1h: commodity avg `0.0416` n `13`; crypto_alt avg `-0.1916` n `240`; crypto_major avg `-0.0231` n `8`; equity avg `-0.0258` n `198`; fx avg `-0.0069` n `6`; index avg `-0.0128` n `27`; metal avg `0.0032` n `21`; unknown avg `2.8751` n `1350`
- 4h: commodity avg `0.0241` n `13`; crypto_alt avg `0.4249` n `240`; crypto_major avg `0.6482` n `8`; equity avg `-0.0164` n `198`; fx avg `0.0025` n `6`; index avg `-0.0248` n `27`; metal avg `0.0156` n `21`; unknown avg `1.438` n `1314`
- 24h: commodity avg `-0.3422` n `13`; crypto_alt avg `2.0491` n `240`; crypto_major avg `2.3743` n `8`; equity avg `0.5803` n `198`; fx avg `0.0143` n `6`; index avg `-0.0135` n `27`; metal avg `-0.0769` n `21`; unknown avg `177.6098` n `1128`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1313`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1101`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0949`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0799`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0773`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0747`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0704`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0633`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0607`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0588`, n `668`, weak_sample_signal
