# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T14:52:36.775687+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_index_leads_crypto: score `1.2559` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.1697` n `13`; crypto_alt avg `-0.6906` n `240`; crypto_major avg `-0.9303` n `8`; equity avg `0.1598` n `169`; fx avg `-0.0196` n `6`; index avg `0.0263` n `27`; metal avg `-0.0391` n `21`; unknown avg `-0.2115` n `1272`
- 1h: commodity avg `-0.017` n `13`; crypto_alt avg `-0.8611` n `240`; crypto_major avg `-1.2198` n `8`; equity avg `-0.0423` n `169`; fx avg `0.0186` n `6`; index avg `0.0361` n `27`; metal avg `0.022` n `21`; unknown avg `2.9206` n `1256`
- 4h: commodity avg `-0.0782` n `13`; crypto_alt avg `-0.7947` n `240`; crypto_major avg `-0.9404` n `8`; equity avg `-0.3844` n `169`; fx avg `-0.0075` n `6`; index avg `0.0257` n `27`; metal avg `-0.0148` n `21`; unknown avg `0.1417` n `1240`
- 24h: commodity avg `-0.3362` n `13`; crypto_alt avg `1.8219` n `240`; crypto_major avg `-0.4141` n `8`; equity avg `5.0895` n `169`; fx avg `0.1245` n `6`; index avg `0.2014` n `27`; metal avg `-0.0837` n `21`; unknown avg `285.0544` n `1134`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1261`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1077`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1001`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0997`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0965`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0962`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0865`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0831`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0806`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0734`, n `668`, weak_sample_signal
