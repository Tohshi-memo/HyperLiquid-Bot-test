# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T15:37:37.352393+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0309` n `13`; crypto_alt avg `-0.2043` n `240`; crypto_major avg `-0.2421` n `8`; equity avg `-0.3584` n `169`; fx avg `0.0044` n `6`; index avg `-0.0613` n `27`; metal avg `-0.0491` n `21`; unknown avg `0.5797` n `1280`
- 1h: commodity avg `-0.0288` n `13`; crypto_alt avg `-0.6273` n `240`; crypto_major avg `-0.5405` n `8`; equity avg `-0.9225` n `169`; fx avg `-0.0053` n `6`; index avg `-0.1271` n `27`; metal avg `0.0107` n `21`; unknown avg `-0.0436` n `1264`
- 4h: commodity avg `-0.002` n `13`; crypto_alt avg `-0.5182` n `240`; crypto_major avg `-0.4482` n `8`; equity avg `-0.305` n `169`; fx avg `0.0342` n `6`; index avg `-0.0744` n `27`; metal avg `0.0084` n `21`; unknown avg `0.3439` n `1250`
- 24h: commodity avg `-0.4025` n `13`; crypto_alt avg `-3.6745` n `240`; crypto_major avg `-3.7827` n `8`; equity avg `-2.7819` n `169`; fx avg `0.1814` n `6`; index avg `-0.3678` n `27`; metal avg `0.005` n `21`; unknown avg `1.1358` n `1115`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1588`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1512`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1409`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1265`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.121`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1187`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1082`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1054`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0989`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0979`, n `668`, weak_sample_signal
