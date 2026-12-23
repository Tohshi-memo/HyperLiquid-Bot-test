# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T08:07:37.961223+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0288` n `13`; crypto_alt avg `0.0022` n `240`; crypto_major avg `0.0011` n `8`; equity avg `-0.0637` n `188`; fx avg `-0.0023` n `6`; index avg `-0.0113` n `27`; metal avg `-0.0412` n `21`; unknown avg `0.0501` n `1320`
- 1h: commodity avg `-0.1637` n `13`; crypto_alt avg `0.541` n `240`; crypto_major avg `0.378` n `8`; equity avg `0.4963` n `188`; fx avg `-0.0089` n `6`; index avg `0.0426` n `27`; metal avg `0.0831` n `21`; unknown avg `2.0883` n `1322`
- 4h: commodity avg `-0.3523` n `13`; crypto_alt avg `0.5239` n `240`; crypto_major avg `0.6375` n `8`; equity avg `0.6285` n `188`; fx avg `0.0112` n `6`; index avg `0.0632` n `27`; metal avg `0.072` n `21`; unknown avg `1.7575` n `1290`
- 24h: commodity avg `-0.0282` n `13`; crypto_alt avg `2.2953` n `240`; crypto_major avg `4.0903` n `8`; equity avg `-0.0459` n `188`; fx avg `-0.0151` n `6`; index avg `0.0427` n `27`; metal avg `0.1043` n `21`; unknown avg `4.8716` n `1016`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1528`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1019`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0833`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0783`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0782`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0709`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0662`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0646`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0614`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0559`, n `668`, weak_sample_signal
