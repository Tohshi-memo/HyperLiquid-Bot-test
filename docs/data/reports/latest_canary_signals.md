# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T15:37:36.212296+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0098` n `13`; crypto_alt avg `-0.0156` n `240`; crypto_major avg `-0.015` n `8`; equity avg `-0.0517` n `169`; fx avg `-0.0044` n `6`; index avg `-0.0171` n `27`; metal avg `0.0002` n `21`; unknown avg `0.8851` n `1279`
- 1h: commodity avg `0.023` n `13`; crypto_alt avg `-0.0796` n `240`; crypto_major avg `0.0168` n `8`; equity avg `-0.0793` n `169`; fx avg `0.0054` n `6`; index avg `-0.0115` n `27`; metal avg `0.0055` n `21`; unknown avg `-0.1855` n `1263`
- 4h: commodity avg `0.0425` n `13`; crypto_alt avg `-0.0213` n `240`; crypto_major avg `0.2684` n `8`; equity avg `0.1674` n `169`; fx avg `0.008` n `6`; index avg `-0.0068` n `27`; metal avg `0.0154` n `21`; unknown avg `364.1357` n `1226`
- 24h: commodity avg `0.058` n `13`; crypto_alt avg `0.401` n `240`; crypto_major avg `0.2736` n `8`; equity avg `0.1533` n `169`; fx avg `0.0096` n `6`; index avg `0.0055` n `27`; metal avg `0.0296` n `21`; unknown avg `312.942` n `1100`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1479`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1444`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1298`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1123`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1067`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1057`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1036`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0904`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0896`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0872`, n `668`, weak_sample_signal
