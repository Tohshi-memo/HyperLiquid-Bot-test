# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T22:52:25.260654+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0061` n `13`; crypto_alt avg `-0.2678` n `240`; crypto_major avg `-0.3172` n `8`; equity avg `-0.0741` n `169`; fx avg `-0.0048` n `6`; index avg `-0.0085` n `27`; metal avg `-0.0182` n `21`; unknown avg `-0.1463` n `1271`
- 1h: commodity avg `-0.0099` n `13`; crypto_alt avg `-0.4183` n `240`; crypto_major avg `-0.9461` n `8`; equity avg `-0.069` n `169`; fx avg `-0.0286` n `6`; index avg `-0.0001` n `27`; metal avg `-0.0164` n `21`; unknown avg `327.8364` n `1251`
- 4h: commodity avg `0.0225` n `13`; crypto_alt avg `1.1755` n `240`; crypto_major avg `0.2549` n `8`; equity avg `-0.0369` n `169`; fx avg `0.042` n `6`; index avg `-0.027` n `27`; metal avg `0.0208` n `21`; unknown avg `47.1424` n `1197`
- 24h: commodity avg `0.0123` n `13`; crypto_alt avg `-0.2435` n `240`; crypto_major avg `-2.3218` n `8`; equity avg `0.1631` n `169`; fx avg `0.0512` n `6`; index avg `-0.0327` n `27`; metal avg `-0.0288` n `21`; unknown avg `244.7647` n `1066`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1172`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0993`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0981`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0883`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0874`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0869`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0796`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0753`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0647`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0636`, n `668`, weak_sample_signal
