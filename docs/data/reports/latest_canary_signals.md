# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T08:07:28.140067+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.002` n `13`; crypto_alt avg `-0.1015` n `239`; crypto_major avg `-0.1009` n `8`; equity avg `-0.0582` n `168`; fx avg `0.0043` n `6`; index avg `-0.0037` n `27`; metal avg `-0.0098` n `20`; unknown avg `0.1155` n `1232`
- 1h: commodity avg `-0.0128` n `13`; crypto_alt avg `-0.0807` n `239`; crypto_major avg `-0.0426` n `8`; equity avg `-0.0958` n `168`; fx avg `0.0064` n `6`; index avg `-0.0115` n `27`; metal avg `-0.0138` n `20`; unknown avg `-0.1226` n `1240`
- 4h: commodity avg `-0.0422` n `13`; crypto_alt avg `-0.3915` n `239`; crypto_major avg `0.176` n `8`; equity avg `0.1031` n `168`; fx avg `0.0055` n `6`; index avg `0.0211` n `27`; metal avg `-0.0191` n `20`; unknown avg `0.3065` n `1200`
- 24h: commodity avg `0.0672` n `13`; crypto_alt avg `-2.2315` n `239`; crypto_major avg `-0.6851` n `8`; equity avg `0.4724` n `168`; fx avg `0.0151` n `6`; index avg `0.0622` n `27`; metal avg `0.0221` n `20`; unknown avg `333.4806` n `1059`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.16`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1379`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1337`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1266`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0855`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0741`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0643`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0631`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0601`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0536`, n `668`, weak_sample_signal
