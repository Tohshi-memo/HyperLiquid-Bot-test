# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T18:07:28.839615+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0169` n `13`; crypto_alt avg `0.2662` n `240`; crypto_major avg `0.4386` n `8`; equity avg `0.1056` n `169`; fx avg `0.0031` n `6`; index avg `0.0055` n `27`; metal avg `0.0128` n `21`; unknown avg `8.0085` n `1251`
- 1h: commodity avg `0.0056` n `13`; crypto_alt avg `-0.3882` n `240`; crypto_major avg `-0.3262` n `8`; equity avg `0.0757` n `169`; fx avg `0.0135` n `6`; index avg `0.0062` n `27`; metal avg `0.0249` n `21`; unknown avg `7.6067` n `1245`
- 4h: commodity avg `0.0051` n `13`; crypto_alt avg `0.33` n `240`; crypto_major avg `1.2132` n `8`; equity avg `0.927` n `169`; fx avg `0.0159` n `6`; index avg `0.1217` n `27`; metal avg `0.1044` n `21`; unknown avg `33.8153` n `1213`
- 24h: commodity avg `0.1186` n `13`; crypto_alt avg `4.5138` n `240`; crypto_major avg `5.4072` n `8`; equity avg `1.3757` n `169`; fx avg `0.0598` n `6`; index avg `0.0773` n `27`; metal avg `0.1716` n `21`; unknown avg `29.1277` n `1073`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1439`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1304`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1166`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.109`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1077`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1001`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0988`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0938`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0774`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.077`, n `668`, weak_sample_signal
