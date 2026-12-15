# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T05:07:39.156224+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0384` n `13`; crypto_alt avg `0.2259` n `240`; crypto_major avg `0.2965` n `8`; equity avg `0.4748` n `169`; fx avg `0.0072` n `6`; index avg `0.074` n `27`; metal avg `0.0837` n `21`; unknown avg `0.6698` n `1261`
- 1h: commodity avg `0.1846` n `13`; crypto_alt avg `0.6471` n `240`; crypto_major avg `0.3116` n `8`; equity avg `0.3888` n `169`; fx avg `0.0357` n `6`; index avg `0.0415` n `27`; metal avg `0.1474` n `21`; unknown avg `1.3054` n `1257`
- 4h: commodity avg `0.2341` n `13`; crypto_alt avg `0.3883` n `240`; crypto_major avg `-0.5766` n `8`; equity avg `0.2223` n `169`; fx avg `0.1388` n `6`; index avg `-0.024` n `27`; metal avg `0.3318` n `21`; unknown avg `1.3749` n `1235`
- 24h: commodity avg `-0.3636` n `13`; crypto_alt avg `-4.1475` n `240`; crypto_major avg `-4.0324` n `8`; equity avg `-1.4073` n `169`; fx avg `0.0903` n `6`; index avg `-0.223` n `27`; metal avg `-0.229` n `21`; unknown avg `258.5188` n `973`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1592`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1422`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1269`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1209`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1202`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1178`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1102`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1066`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1016`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0997`, n `668`, weak_sample_signal
