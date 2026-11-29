# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T01:22:24.801140+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.024` n `13`; crypto_alt avg `-0.075` n `239`; crypto_major avg `-0.0639` n `8`; equity avg `-0.0079` n `168`; fx avg `0.0001` n `6`; index avg `-0.0023` n `27`; metal avg `-0.0091` n `20`; unknown avg `-0.2372` n `1262`
- 1h: commodity avg `-0.1799` n `13`; crypto_alt avg `-0.2235` n `239`; crypto_major avg `-0.2177` n `8`; equity avg `0.0168` n `168`; fx avg `0.0003` n `6`; index avg `-0.002` n `27`; metal avg `-0.0042` n `20`; unknown avg `0.5638` n `1258`
- 4h: commodity avg `0.0428` n `13`; crypto_alt avg `-0.0363` n `239`; crypto_major avg `-0.097` n `8`; equity avg `0.109` n `168`; fx avg `0.0042` n `6`; index avg `0.014` n `27`; metal avg `0.006` n `20`; unknown avg `2.3688` n `1228`
- 24h: commodity avg `0.1424` n `13`; crypto_alt avg `-3.8411` n `239`; crypto_major avg `-1.8746` n `8`; equity avg `-0.0963` n `168`; fx avg `-0.0059` n `6`; index avg `-0.0302` n `27`; metal avg `0.0152` n `20`; unknown avg `0.4581` n `1065`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1595`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1433`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1258`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1229`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0845`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0837`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.073`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0639`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.058`, n `668`, weak_sample_signal
