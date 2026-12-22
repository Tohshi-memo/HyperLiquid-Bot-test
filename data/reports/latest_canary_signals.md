# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T09:14:11.448822+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0084` n `13`; crypto_alt avg `0.1964` n `240`; crypto_major avg `0.2577` n `8`; equity avg `0.2167` n `188`; fx avg `0.002` n `6`; index avg `0.0005` n `27`; metal avg `0.0551` n `21`; unknown avg `0.1928` n `1272`
- 1h: commodity avg `0.1826` n `13`; crypto_alt avg `1.0478` n `240`; crypto_major avg `1.3434` n `8`; equity avg `0.2877` n `188`; fx avg `0.0342` n `6`; index avg `-0.005` n `27`; metal avg `0.1212` n `21`; unknown avg `1.0905` n `1264`
- 4h: commodity avg `0.4257` n `13`; crypto_alt avg `0.093` n `240`; crypto_major avg `-0.3372` n `8`; equity avg `-0.9303` n `188`; fx avg `0.0545` n `6`; index avg `-0.0931` n `27`; metal avg `-0.0002` n `21`; unknown avg `0.2997` n `1208`
- 24h: commodity avg `0.9071` n `13`; crypto_alt avg `-1.2778` n `240`; crypto_major avg `-0.6058` n `8`; equity avg `-2.9054` n `187`; fx avg `0.1165` n `6`; index avg `-0.2686` n `27`; metal avg `-0.3528` n `21`; unknown avg `1.0105` n `976`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1235`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1117`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1036`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0792`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.078`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0741`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0723`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0696`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0669`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0664`, n `668`, weak_sample_signal
