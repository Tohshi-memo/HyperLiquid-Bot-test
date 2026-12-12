# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T12:22:30.902731+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0117` n `13`; crypto_alt avg `0.0207` n `240`; crypto_major avg `0.0879` n `8`; equity avg `-0.0056` n `169`; fx avg `0.0054` n `6`; index avg `0.0008` n `27`; metal avg `0.0` n `21`; unknown avg `0.0108` n `1267`
- 1h: commodity avg `-0.007` n `13`; crypto_alt avg `-0.041` n `240`; crypto_major avg `0.0526` n `8`; equity avg `-0.0165` n `169`; fx avg `0.0067` n `6`; index avg `-0.0023` n `27`; metal avg `0.0025` n `21`; unknown avg `-0.0666` n `1231`
- 4h: commodity avg `0.0775` n `13`; crypto_alt avg `-0.4375` n `240`; crypto_major avg `0.1348` n `8`; equity avg `0.0877` n `169`; fx avg `0.0022` n `6`; index avg `0.0063` n `27`; metal avg `0.0082` n `21`; unknown avg `0.1088` n `1225`
- 24h: commodity avg `-0.3401` n `13`; crypto_alt avg `-0.1682` n `240`; crypto_major avg `1.1367` n `8`; equity avg `0.2216` n `169`; fx avg `-0.107` n `6`; index avg `0.0902` n `27`; metal avg `-0.0798` n `21`; unknown avg `3.6721` n `1107`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1682`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1215`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1137`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1135`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1093`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0995`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.097`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0957`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0949`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0928`, n `668`, weak_sample_signal
