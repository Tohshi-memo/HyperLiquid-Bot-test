# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T17:07:32.340610+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.1851` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0232` n `13`; crypto_alt avg `-0.4037` n `240`; crypto_major avg `-0.2102` n `8`; equity avg `-0.2753` n `169`; fx avg `0.0093` n `6`; index avg `-0.0289` n `27`; metal avg `0.0117` n `21`; unknown avg `0.0043` n `1266`
- 1h: commodity avg `-0.1225` n `13`; crypto_alt avg `-0.4118` n `240`; crypto_major avg `-0.0295` n `8`; equity avg `-0.3614` n `169`; fx avg `0.0411` n `6`; index avg `-0.0522` n `27`; metal avg `-0.0062` n `21`; unknown avg `0.0498` n `1266`
- 4h: commodity avg `-0.2652` n `13`; crypto_alt avg `-1.3088` n `240`; crypto_major avg `-1.2939` n `8`; equity avg `-0.3418` n `169`; fx avg `0.0403` n `6`; index avg `-0.1088` n `27`; metal avg `0.0027` n `21`; unknown avg `29.9111` n `1252`
- 24h: commodity avg `-0.4756` n `13`; crypto_alt avg `-2.9772` n `240`; crypto_major avg `-2.8187` n `8`; equity avg `-0.9364` n `169`; fx avg `0.2485` n `6`; index avg `-0.2031` n `27`; metal avg `0.3264` n `21`; unknown avg `33.5018` n `1113`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1582`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1451`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1345`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1188`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1184`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1158`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1156`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1054`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1028`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.101`, n `668`, weak_sample_signal
