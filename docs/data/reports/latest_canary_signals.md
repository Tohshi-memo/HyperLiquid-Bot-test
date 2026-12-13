# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T21:07:24.380978+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0036` n `13`; crypto_alt avg `-0.0708` n `240`; crypto_major avg `0.0577` n `8`; equity avg `0.0246` n `169`; fx avg `0.0104` n `6`; index avg `-0.004` n `27`; metal avg `-0.01` n `21`; unknown avg `-0.0215` n `1245`
- 1h: commodity avg `-0.0004` n `13`; crypto_alt avg `0.1023` n `240`; crypto_major avg `0.2729` n `8`; equity avg `0.0369` n `169`; fx avg `0.0021` n `6`; index avg `-0.0033` n `27`; metal avg `-0.0217` n `21`; unknown avg `0.4496` n `1241`
- 4h: commodity avg `0.0254` n `13`; crypto_alt avg `0.37` n `240`; crypto_major avg `0.7279` n `8`; equity avg `0.1072` n `169`; fx avg `0.0229` n `6`; index avg `0.0041` n `27`; metal avg `-0.0049` n `21`; unknown avg `1.4501` n `1219`
- 24h: commodity avg `0.0375` n `13`; crypto_alt avg `0.214` n `240`; crypto_major avg `1.0257` n `8`; equity avg `0.1893` n `169`; fx avg `0.0113` n `6`; index avg `0.0203` n `27`; metal avg `0.0076` n `21`; unknown avg `0.0609` n `1090`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.145`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1447`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1265`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1123`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1035`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.103`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.101`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0958`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0927`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0905`, n `668`, weak_sample_signal
