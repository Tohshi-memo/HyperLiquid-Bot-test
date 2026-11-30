# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T16:37:29.055440+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.1665` n `13`; crypto_alt avg `0.1258` n `239`; crypto_major avg `-0.0766` n `8`; equity avg `-0.2569` n `168`; fx avg `-0.0116` n `6`; index avg `-0.0398` n `27`; metal avg `-0.0411` n `21`; unknown avg `2.2275` n `1265`
- 1h: commodity avg `-0.2762` n `13`; crypto_alt avg `0.682` n `239`; crypto_major avg `0.3612` n `8`; equity avg `0.3815` n `168`; fx avg `-0.034` n `6`; index avg `0.0025` n `27`; metal avg `-0.059` n `21`; unknown avg `-0.2481` n `1249`
- 4h: commodity avg `-0.2018` n `13`; crypto_alt avg `-0.2399` n `239`; crypto_major avg `-0.6592` n `8`; equity avg `0.7941` n `168`; fx avg `-0.1242` n `6`; index avg `0.0027` n `27`; metal avg `-0.2554` n `21`; unknown avg `5.9639` n `1245`
- 24h: commodity avg `-0.1326` n `13`; crypto_alt avg `-0.521` n `239`; crypto_major avg `-1.0754` n `8`; equity avg `1.7083` n `168`; fx avg `-0.2937` n `6`; index avg `0.1801` n `27`; metal avg `-0.4465` n `20`; unknown avg `9.637` n `1019`

## Correlations

- risk_on_score -> commodity_forward_1h_return_pct: corr `0.113`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1073`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1067`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1045`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0918`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0835`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0808`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0678`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `0.0589`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0506`, n `668`, weak_sample_signal
