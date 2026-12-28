# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T20:22:37.780547+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.74` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0381` n `13`; crypto_alt avg `0.147` n `240`; crypto_major avg `0.0946` n `8`; equity avg `0.0877` n `206`; fx avg `0.0041` n `6`; index avg `0.0097` n `27`; metal avg `0.0244` n `21`; unknown avg `-0.08` n `1374`
- 1h: commodity avg `0.1385` n `13`; crypto_alt avg `0.2324` n `240`; crypto_major avg `0.3727` n `8`; equity avg `0.2003` n `206`; fx avg `0.0076` n `6`; index avg `0.007` n `27`; metal avg `0.0184` n `21`; unknown avg `-0.1782` n `1328`
- 4h: commodity avg `0.1324` n `13`; crypto_alt avg `0.4853` n `240`; crypto_major avg `0.7481` n `8`; equity avg `0.8671` n `206`; fx avg `0.0095` n `6`; index avg `0.0778` n `27`; metal avg `0.0633` n `21`; unknown avg `5.6022` n `1328`
- 24h: commodity avg `-0.7306` n `13`; crypto_alt avg `-3.2715` n `240`; crypto_major avg `-2.6665` n `8`; equity avg `-1.0463` n `206`; fx avg `0.0663` n `6`; index avg `-0.0369` n `27`; metal avg `-0.4918` n `21`; unknown avg `11.5801` n `987`

## Correlations

- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1224`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.12`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1182`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1123`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1072`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.105`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1015`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0972`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0895`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0885`, n `668`, weak_sample_signal
