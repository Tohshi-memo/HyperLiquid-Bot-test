# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T09:22:31.181306+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0178` n `13`; crypto_alt avg `0.0397` n `240`; crypto_major avg `-0.0426` n `8`; equity avg `0.1488` n `188`; fx avg `-0.0125` n `6`; index avg `0.0076` n `27`; metal avg `-0.0288` n `21`; unknown avg `145.4155` n `1376`
- 1h: commodity avg `-0.1431` n `13`; crypto_alt avg `0.2674` n `240`; crypto_major avg `0.0562` n `8`; equity avg `0.1813` n `188`; fx avg `0.0461` n `6`; index avg `0.0293` n `27`; metal avg `0.0807` n `21`; unknown avg `0.2476` n `1346`
- 4h: commodity avg `-0.3837` n `13`; crypto_alt avg `0.8108` n `240`; crypto_major avg `0.6076` n `8`; equity avg `0.5417` n `188`; fx avg `0.0535` n `6`; index avg `0.0702` n `27`; metal avg `0.2202` n `21`; unknown avg `2.1241` n `1278`
- 24h: commodity avg `-0.3152` n `13`; crypto_alt avg `1.2873` n `240`; crypto_major avg `2.391` n `8`; equity avg `-0.3964` n `188`; fx avg `-0.015` n `6`; index avg `0.0546` n `27`; metal avg `0.0576` n `21`; unknown avg `3.0996` n `1024`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1644`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1037`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.081`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0778`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0761`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0709`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0689`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0619`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.0541`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0537`, n `668`, weak_sample_signal
