# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T20:07:25.543900+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0148` n `13`; crypto_alt avg `-0.0744` n `240`; crypto_major avg `-0.0615` n `8`; equity avg `-0.0328` n `169`; fx avg `0.0054` n `6`; index avg `-0.0027` n `27`; metal avg `-0.0036` n `21`; unknown avg `0.5198` n `1249`
- 1h: commodity avg `0.0635` n `13`; crypto_alt avg `-0.0303` n `240`; crypto_major avg `-0.0698` n `8`; equity avg `-0.0173` n `169`; fx avg `0.004` n `6`; index avg `-0.0021` n `27`; metal avg `0.0021` n `21`; unknown avg `0.0828` n `1237`
- 4h: commodity avg `0.013` n `13`; crypto_alt avg `0.0351` n `240`; crypto_major avg `0.1767` n `8`; equity avg `0.0699` n `169`; fx avg `0.0097` n `6`; index avg `0.0116` n `27`; metal avg `0.0137` n `21`; unknown avg `654.0388` n `1213`
- 24h: commodity avg `0.0453` n `13`; crypto_alt avg `0.0181` n `240`; crypto_major avg `0.8053` n `8`; equity avg `0.1467` n `169`; fx avg `0.0126` n `6`; index avg `0.0221` n `27`; metal avg `0.0349` n `21`; unknown avg `0.2559` n `1044`

## Correlations

- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1454`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1449`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1277`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1147`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1039`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1034`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1033`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.097`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0945`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal
