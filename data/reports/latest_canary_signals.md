# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T03:22:34.421223+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.1245` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0105` n `13`; crypto_alt avg `0.2797` n `240`; crypto_major avg `0.2077` n `8`; equity avg `-0.0082` n `169`; fx avg `0.0054` n `6`; index avg `0.0014` n `27`; metal avg `0.0617` n `21`; unknown avg `0.9926` n `1274`
- 1h: commodity avg `-0.0415` n `13`; crypto_alt avg `0.6662` n `240`; crypto_major avg `0.4447` n `8`; equity avg `0.5652` n `169`; fx avg `0.0047` n `6`; index avg `0.0591` n `27`; metal avg `0.2797` n `21`; unknown avg `0.2375` n `1264`
- 4h: commodity avg `-0.2431` n `13`; crypto_alt avg `0.0181` n `240`; crypto_major avg `-1.2642` n `8`; equity avg `-1.7635` n `169`; fx avg `-0.0201` n `6`; index avg `-0.1397` n `27`; metal avg `-0.4247` n `21`; unknown avg `5.2979` n `1238`
- 24h: commodity avg `-0.3343` n `13`; crypto_alt avg `1.5928` n `240`; crypto_major avg `3.3226` n `8`; equity avg `2.342` n `169`; fx avg `0.0844` n `6`; index avg `0.1135` n `27`; metal avg `0.136` n `21`; unknown avg `153.2534` n `1006`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1411`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1248`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1076`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1048`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0973`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0888`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0865`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0815`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0761`, n `668`, weak_sample_signal
