# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T10:22:39.422505+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.368` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0171` n `13`; crypto_alt avg `-0.0943` n `240`; crypto_major avg `-0.0164` n `8`; equity avg `0.1226` n `169`; fx avg `0.0197` n `6`; index avg `0.0067` n `27`; metal avg `0.1067` n `21`; unknown avg `0.5656` n `1272`
- 1h: commodity avg `0.1566` n `13`; crypto_alt avg `-0.322` n `240`; crypto_major avg `-0.0325` n `8`; equity avg `0.2342` n `169`; fx avg `0.0229` n `6`; index avg `0.0141` n `27`; metal avg `0.1517` n `21`; unknown avg `1.1412` n `1258`
- 4h: commodity avg `-0.0299` n `13`; crypto_alt avg `-1.0146` n `240`; crypto_major avg `-1.3992` n `8`; equity avg `-0.1311` n `169`; fx avg `-0.0` n `6`; index avg `-0.0312` n `27`; metal avg `-0.0509` n `21`; unknown avg `106.9975` n `1140`
- 24h: commodity avg `-0.1438` n `13`; crypto_alt avg `0.2947` n `240`; crypto_major avg `-0.7896` n `8`; equity avg `1.9907` n `169`; fx avg `0.0024` n `6`; index avg `0.0973` n `27`; metal avg `-0.054` n `21`; unknown avg `81.7439` n `1070`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1559`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1144`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1038`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0937`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0819`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.077`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0751`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0639`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0604`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0541`, n `668`, weak_sample_signal
