# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T10:37:28.013082+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0411` n `13`; crypto_alt avg `0.1954` n `240`; crypto_major avg `0.1414` n `8`; equity avg `0.118` n `170`; fx avg `0.0243` n `6`; index avg `0.0046` n `27`; metal avg `0.0109` n `21`; unknown avg `0.0996` n `1279`
- 1h: commodity avg `0.0252` n `13`; crypto_alt avg `-0.1158` n `240`; crypto_major avg `-0.4805` n `8`; equity avg `-0.1086` n `170`; fx avg `0.0479` n `6`; index avg `-0.0142` n `27`; metal avg `-0.0066` n `21`; unknown avg `-0.072` n `1261`
- 4h: commodity avg `-0.231` n `13`; crypto_alt avg `-0.2984` n `240`; crypto_major avg `-0.3781` n `8`; equity avg `0.9555` n `170`; fx avg `0.1156` n `6`; index avg `0.1181` n `27`; metal avg `-0.1907` n `21`; unknown avg `-0.1111` n `1167`
- 24h: commodity avg `-0.2838` n `13`; crypto_alt avg `0.3362` n `240`; crypto_major avg `-1.4636` n `8`; equity avg `1.196` n `170`; fx avg `0.0207` n `6`; index avg `0.183` n `27`; metal avg `-0.2386` n `21`; unknown avg `280.064` n `1112`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1281`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1184`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1134`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.097`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0932`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0829`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0815`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0789`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0762`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.076`, n `668`, weak_sample_signal
