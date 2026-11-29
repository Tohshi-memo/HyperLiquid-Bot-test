# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T00:52:28.517674+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0986` n `13`; crypto_alt avg `-0.0742` n `239`; crypto_major avg `-0.0375` n `8`; equity avg `0.0239` n `168`; fx avg `-0.0074` n `6`; index avg `-0.0009` n `27`; metal avg `0.0008` n `20`; unknown avg `1.3866` n `1264`
- 1h: commodity avg `-0.0123` n `13`; crypto_alt avg `-0.3797` n `239`; crypto_major avg `-0.3329` n `8`; equity avg `0.0169` n `168`; fx avg `-0.0029` n `6`; index avg `-0.0025` n `27`; metal avg `-0.0072` n `20`; unknown avg `200.3574` n `1252`
- 4h: commodity avg `0.1238` n `13`; crypto_alt avg `-0.0968` n `239`; crypto_major avg `-0.1224` n `8`; equity avg `0.1136` n `168`; fx avg `0.0024` n `6`; index avg `0.0173` n `27`; metal avg `0.013` n `20`; unknown avg `43.0707` n `1188`
- 24h: commodity avg `0.2466` n `13`; crypto_alt avg `-3.5898` n `239`; crypto_major avg `-1.4364` n `8`; equity avg `0.0329` n `168`; fx avg `-0.001` n `6`; index avg `-0.0121` n `27`; metal avg `0.0266` n `20`; unknown avg `1.2212` n `1067`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1607`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1447`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1266`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.124`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0865`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0856`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0825`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0701`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0637`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0588`, n `668`, weak_sample_signal
