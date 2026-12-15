# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T18:52:30.216725+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0047` n `13`; crypto_alt avg `-0.0999` n `240`; crypto_major avg `-0.0852` n `8`; equity avg `-0.2334` n `169`; fx avg `-0.0096` n `6`; index avg `-0.0169` n `27`; metal avg `0.0052` n `21`; unknown avg `-0.0025` n `1280`
- 1h: commodity avg `-0.13` n `13`; crypto_alt avg `0.6764` n `240`; crypto_major avg `0.932` n `8`; equity avg `-0.2186` n `169`; fx avg `0.0059` n `6`; index avg `-0.0031` n `27`; metal avg `0.0788` n `21`; unknown avg `0.081` n `1266`
- 4h: commodity avg `-0.4878` n `13`; crypto_alt avg `-0.3817` n `240`; crypto_major avg `0.2886` n `8`; equity avg `-0.5398` n `169`; fx avg `0.0436` n `6`; index avg `-0.115` n `27`; metal avg `0.0132` n `21`; unknown avg `32.9537` n `1254`
- 24h: commodity avg `-0.7428` n `13`; crypto_alt avg `-2.1544` n `240`; crypto_major avg `-1.7503` n `8`; equity avg `-1.3401` n `169`; fx avg `0.2595` n `6`; index avg `-0.2585` n `27`; metal avg `0.4509` n `21`; unknown avg `77.4062` n `1125`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1513`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1404`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1231`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1154`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1129`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1106`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1044`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1003`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0969`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `0.0901`, n `668`, weak_sample_signal
