# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T18:37:43.986510+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0484` n `13`; crypto_alt avg `0.0934` n `240`; crypto_major avg `0.2811` n `8`; equity avg `0.3903` n `169`; fx avg `0.0066` n `6`; index avg `0.049` n `27`; metal avg `0.0468` n `21`; unknown avg `0.2447` n `1277`
- 1h: commodity avg `0.0666` n `13`; crypto_alt avg `-0.1161` n `240`; crypto_major avg `-0.0459` n `8`; equity avg `0.5632` n `169`; fx avg `0.0048` n `6`; index avg `0.0802` n `27`; metal avg `0.0706` n `21`; unknown avg `0.4223` n `1263`
- 4h: commodity avg `-0.0303` n `13`; crypto_alt avg `-1.0854` n `240`; crypto_major avg `-0.6883` n `8`; equity avg `-1.5497` n `169`; fx avg `-0.0554` n `6`; index avg `-0.1256` n `27`; metal avg `-0.2633` n `21`; unknown avg `0.0694` n `1253`
- 24h: commodity avg `0.0608` n `13`; crypto_alt avg `-1.5543` n `240`; crypto_major avg `-1.519` n `8`; equity avg `-1.1496` n `169`; fx avg `-0.1193` n `6`; index avg `-0.0783` n `27`; metal avg `-0.8178` n `21`; unknown avg `1.5698` n `1019`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1733`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1186`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1185`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1182`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1175`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1125`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.111`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1079`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0995`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0845`, n `668`, weak_sample_signal
