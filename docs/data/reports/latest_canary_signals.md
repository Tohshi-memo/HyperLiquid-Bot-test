# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T16:22:25.663847+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0069` n `13`; crypto_alt avg `0.0603` n `240`; crypto_major avg `0.0465` n `8`; equity avg `-0.0043` n `170`; fx avg `0.0023` n `6`; index avg `-0.0001` n `27`; metal avg `-0.001` n `21`; unknown avg `1.6751` n `1290`
- 1h: commodity avg `0.0066` n `13`; crypto_alt avg `0.1428` n `240`; crypto_major avg `-0.1143` n `8`; equity avg `-0.0464` n `170`; fx avg `0.0125` n `6`; index avg `-0.0016` n `27`; metal avg `0.0034` n `21`; unknown avg `1.4704` n `1248`
- 4h: commodity avg `0.0433` n `13`; crypto_alt avg `0.1883` n `240`; crypto_major avg `0.0957` n `8`; equity avg `-0.0102` n `170`; fx avg `0.0182` n `6`; index avg `0.0038` n `27`; metal avg `-0.0119` n `21`; unknown avg `1.5405` n `1244`
- 24h: commodity avg `-0.1172` n `13`; crypto_alt avg `3.3159` n `240`; crypto_major avg `4.0526` n `8`; equity avg `1.7122` n `170`; fx avg `0.0506` n `6`; index avg `0.0663` n `27`; metal avg `0.1391` n `21`; unknown avg `26.419` n `947`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1149`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.088`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.081`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0794`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0753`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0752`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0716`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0695`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0686`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0679`, n `668`, weak_sample_signal
