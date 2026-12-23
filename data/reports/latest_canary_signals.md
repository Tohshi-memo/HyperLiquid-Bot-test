# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T18:07:41.483661+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0904` n `13`; crypto_alt avg `0.0297` n `240`; crypto_major avg `0.0728` n `8`; equity avg `0.0718` n `196`; fx avg `0.0051` n `6`; index avg `-0.0018` n `27`; metal avg `-0.0438` n `21`; unknown avg `-0.0088` n `1344`
- 1h: commodity avg `-0.0241` n `13`; crypto_alt avg `0.5179` n `240`; crypto_major avg `0.5884` n `8`; equity avg `0.5126` n `196`; fx avg `-0.0124` n `6`; index avg `0.039` n `27`; metal avg `0.0562` n `21`; unknown avg `0.9833` n `1346`
- 4h: commodity avg `0.0099` n `13`; crypto_alt avg `0.4957` n `240`; crypto_major avg `0.5918` n `8`; equity avg `1.1538` n `196`; fx avg `-0.021` n `6`; index avg `0.0934` n `27`; metal avg `0.2688` n `21`; unknown avg `1.8723` n `1328`
- 24h: commodity avg `-0.7109` n `13`; crypto_alt avg `3.2201` n `240`; crypto_major avg `3.4091` n `8`; equity avg `1.6928` n `194`; fx avg `-0.0846` n `6`; index avg `0.1707` n `27`; metal avg `0.3677` n `21`; unknown avg `4.9442` n `1112`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1514`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1042`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.097`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0933`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0903`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0902`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.084`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0746`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0675`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0669`, n `668`, weak_sample_signal
