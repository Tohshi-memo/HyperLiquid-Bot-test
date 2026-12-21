# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T21:07:39.009739+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0222` n `13`; crypto_alt avg `0.3766` n `240`; crypto_major avg `0.526` n `8`; equity avg `0.3602` n `188`; fx avg `0.0043` n `6`; index avg `0.0333` n `27`; metal avg `0.0182` n `21`; unknown avg `0.5334` n `1124`
- 1h: commodity avg `0.1204` n `13`; crypto_alt avg `0.1441` n `240`; crypto_major avg `0.0328` n `8`; equity avg `0.1985` n `188`; fx avg `-0.0078` n `6`; index avg `0.0274` n `27`; metal avg `0.0212` n `21`; unknown avg `3.104` n `1120`
- 4h: commodity avg `0.145` n `13`; crypto_alt avg `-0.0822` n `240`; crypto_major avg `-0.6814` n `8`; equity avg `0.3351` n `188`; fx avg `-0.0039` n `6`; index avg `0.0722` n `27`; metal avg `-0.0169` n `21`; unknown avg `5.974` n `1102`
- 24h: commodity avg `0.3216` n `13`; crypto_alt avg `-3.3872` n `240`; crypto_major avg `-3.4698` n `8`; equity avg `0.1709` n `187`; fx avg `-0.1222` n `6`; index avg `0.0292` n `27`; metal avg `-0.2308` n `21`; unknown avg `-0.1938` n `842`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1273`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.093`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0845`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0844`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0788`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0753`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0712`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0684`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0674`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0608`, n `668`, weak_sample_signal
