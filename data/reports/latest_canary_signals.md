# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T00:22:22.523702+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0015` n `13`; crypto_alt avg `0.3711` n `240`; crypto_major avg `0.3779` n `8`; equity avg `0.0903` n `169`; fx avg `0.0005` n `6`; index avg `0.0069` n `27`; metal avg `0.0051` n `21`; unknown avg `1.0553` n `1268`
- 1h: commodity avg `-0.0061` n `13`; crypto_alt avg `0.7085` n `240`; crypto_major avg `0.6032` n `8`; equity avg `0.1372` n `169`; fx avg `0.0032` n `6`; index avg `0.0024` n `27`; metal avg `-0.0226` n `21`; unknown avg `1.1211` n `1250`
- 4h: commodity avg `-0.0033` n `13`; crypto_alt avg `0.0014` n `240`; crypto_major avg `0.0271` n `8`; equity avg `-0.0738` n `169`; fx avg `0.0112` n `6`; index avg `-0.0122` n `27`; metal avg `-0.0299` n `21`; unknown avg `8.2954` n `1174`
- 24h: commodity avg `-0.0381` n `13`; crypto_alt avg `-0.3664` n `240`; crypto_major avg `0.3205` n `8`; equity avg `0.3662` n `169`; fx avg `0.0172` n `6`; index avg `-0.0057` n `27`; metal avg `-0.0044` n `21`; unknown avg `109.7617` n `1101`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1599`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1358`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1206`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1111`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1079`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1039`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0975`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.096`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0856`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0837`, n `668`, weak_sample_signal
