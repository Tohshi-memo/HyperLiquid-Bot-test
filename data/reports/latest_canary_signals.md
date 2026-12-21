# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T17:07:47.937746+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0421` n `13`; crypto_alt avg `-0.1132` n `240`; crypto_major avg `-0.1875` n `8`; equity avg `0.0505` n `188`; fx avg `-0.0102` n `6`; index avg `0.0065` n `27`; metal avg `-0.0153` n `21`; unknown avg `0.2336` n `1272`
- 1h: commodity avg `0.042` n `13`; crypto_alt avg `0.0779` n `240`; crypto_major avg `0.0022` n `8`; equity avg `-0.1086` n `188`; fx avg `-0.0345` n `6`; index avg `-0.0331` n `27`; metal avg `-0.0049` n `21`; unknown avg `0.088` n `1272`
- 4h: commodity avg `0.1516` n `13`; crypto_alt avg `-0.7157` n `240`; crypto_major avg `-0.0616` n `8`; equity avg `-0.7962` n `187`; fx avg `-0.0179` n `6`; index avg `-0.1311` n `27`; metal avg `-0.1059` n `21`; unknown avg `-0.1578` n `1260`
- 24h: commodity avg `0.1319` n `13`; crypto_alt avg `-3.4526` n `240`; crypto_major avg `-2.6962` n `8`; equity avg `-0.0514` n `187`; fx avg `-0.122` n `6`; index avg `-0.0254` n `27`; metal avg `-0.2071` n `21`; unknown avg `-0.4222` n `858`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1283`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0887`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0861`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0798`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0759`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0752`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0722`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0667`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0578`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0573`, n `668`, weak_sample_signal
