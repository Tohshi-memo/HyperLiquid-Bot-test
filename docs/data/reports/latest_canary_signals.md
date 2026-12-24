# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T00:52:35.453183+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0286` n `13`; crypto_alt avg `-0.1391` n `240`; crypto_major avg `-0.2395` n `8`; equity avg `-0.3312` n `196`; fx avg `0.0195` n `6`; index avg `-0.0456` n `27`; metal avg `-0.0373` n `21`; unknown avg `1.3785` n `1370`
- 1h: commodity avg `-0.0513` n `13`; crypto_alt avg `-0.3683` n `240`; crypto_major avg `-0.2012` n `8`; equity avg `-0.4609` n `196`; fx avg `-0.0179` n `6`; index avg `-0.0775` n `27`; metal avg `-0.0404` n `21`; unknown avg `0.8722` n `1338`
- 4h: commodity avg `-0.1486` n `13`; crypto_alt avg `-0.156` n `240`; crypto_major avg `-0.0` n `8`; equity avg `-0.092` n `196`; fx avg `-0.0362` n `6`; index avg `-0.0341` n `27`; metal avg `-0.0387` n `21`; unknown avg `216.8291` n `1164`
- 24h: commodity avg `-0.7813` n `13`; crypto_alt avg `0.2068` n `240`; crypto_major avg `-0.3369` n `8`; equity avg `0.9168` n `196`; fx avg `-0.0849` n `6`; index avg `0.0326` n `27`; metal avg `0.2055` n `21`; unknown avg `1.3388` n `1102`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1402`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1065`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1045`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0971`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.092`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0896`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0859`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0828`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0802`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0742`, n `668`, weak_sample_signal
