# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T09:07:26.608347+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0412` n `13`; crypto_alt avg `-0.128` n `240`; crypto_major avg `-0.2466` n `8`; equity avg `-0.0961` n `169`; fx avg `0.0189` n `6`; index avg `-0.0231` n `27`; metal avg `-0.0148` n `21`; unknown avg `40.3065` n `1241`
- 1h: commodity avg `0.0899` n `13`; crypto_alt avg `-0.4239` n `240`; crypto_major avg `-0.795` n `8`; equity avg `-0.3882` n `169`; fx avg `0.0403` n `6`; index avg `-0.0624` n `27`; metal avg `-0.137` n `21`; unknown avg `47.1706` n `1063`
- 4h: commodity avg `-0.0634` n `13`; crypto_alt avg `-0.6894` n `240`; crypto_major avg `-0.5631` n `8`; equity avg `0.0034` n `169`; fx avg `0.0149` n `6`; index avg `-0.022` n `27`; metal avg `-0.2554` n `21`; unknown avg `47.8749` n `1045`
- 24h: commodity avg `0.2231` n `13`; crypto_alt avg `-0.6977` n `240`; crypto_major avg `-1.3721` n `8`; equity avg `-0.9655` n `169`; fx avg `-0.0028` n `6`; index avg `-0.0664` n `27`; metal avg `-0.5681` n `21`; unknown avg `0.2903` n `984`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1653`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1215`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.115`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1091`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1084`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1062`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.103`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1004`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0868`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0835`, n `668`, weak_sample_signal
