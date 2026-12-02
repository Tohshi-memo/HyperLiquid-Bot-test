# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T12:52:25.023403+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0175` n `13`; crypto_alt avg `-0.1214` n `240`; crypto_major avg `-0.0862` n `8`; equity avg `-0.059` n `168`; fx avg `-0.0076` n `6`; index avg `-0.0001` n `27`; metal avg `0.0487` n `21`; unknown avg `1.9186` n `1267`
- 1h: commodity avg `-0.0219` n `13`; crypto_alt avg `0.1607` n `240`; crypto_major avg `-0.1104` n `8`; equity avg `0.2141` n `168`; fx avg `-0.0312` n `6`; index avg `0.0227` n `27`; metal avg `0.0441` n `21`; unknown avg `39.5901` n `1251`
- 4h: commodity avg `0.0753` n `13`; crypto_alt avg `0.249` n `240`; crypto_major avg `-0.292` n `8`; equity avg `0.501` n `168`; fx avg `0.0356` n `6`; index avg `0.064` n `27`; metal avg `0.1869` n `21`; unknown avg `126.8986` n `1207`
- 24h: commodity avg `1.0145` n `13`; crypto_alt avg `-0.8816` n `240`; crypto_major avg `-1.8138` n `8`; equity avg `-0.6566` n `168`; fx avg `0.0273` n `6`; index avg `-0.0005` n `27`; metal avg `-0.0737` n `21`; unknown avg `4.1056` n `1100`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.104`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0801`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0752`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0746`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.073`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0696`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0647`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0604`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0584`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0533`, n `668`, weak_sample_signal
