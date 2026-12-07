# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T18:37:38.002557+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.5927` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0195` n `13`; crypto_alt avg `-0.0038` n `240`; crypto_major avg `-0.2833` n `8`; equity avg `0.1506` n `169`; fx avg `-0.0008` n `6`; index avg `0.0194` n `27`; metal avg `0.0599` n `21`; unknown avg `246.2167` n `1272`
- 1h: commodity avg `-0.0085` n `13`; crypto_alt avg `1.272` n `240`; crypto_major avg `1.1186` n `8`; equity avg `0.6883` n `169`; fx avg `0.0069` n `6`; index avg `0.0665` n `27`; metal avg `0.1333` n `21`; unknown avg `3.4945` n `1258`
- 4h: commodity avg `-0.3197` n `13`; crypto_alt avg `1.5055` n `240`; crypto_major avg `1.5308` n `8`; equity avg `1.1243` n `169`; fx avg `0.0236` n `6`; index avg `0.0627` n `27`; metal avg `-0.0619` n `21`; unknown avg `589.6192` n `1242`
- 24h: commodity avg `-0.6122` n `13`; crypto_alt avg `0.9691` n `240`; crypto_major avg `0.2041` n `8`; equity avg `-3.5199` n `169`; fx avg `-0.0702` n `6`; index avg `-0.2908` n `27`; metal avg `-0.4271` n `21`; unknown avg `250.78` n `1033`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1386`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1191`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1188`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1129`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1011`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0962`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0926`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0873`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0871`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0831`, n `668`, weak_sample_signal
