# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T09:07:36.530914+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0407` n `13`; crypto_alt avg `-0.0897` n `240`; crypto_major avg `-0.214` n `8`; equity avg `0.2315` n `169`; fx avg `-0.0103` n `6`; index avg `0.0404` n `27`; metal avg `0.05` n `21`; unknown avg `0.2275` n `1254`
- 1h: commodity avg `-0.0809` n `13`; crypto_alt avg `0.4355` n `240`; crypto_major avg `0.3347` n `8`; equity avg `0.2908` n `169`; fx avg `-0.0471` n `6`; index avg `0.0503` n `27`; metal avg `0.0266` n `21`; unknown avg `0.5376` n `1214`
- 4h: commodity avg `0.289` n `13`; crypto_alt avg `1.1043` n `240`; crypto_major avg `0.4207` n `8`; equity avg `0.3764` n `169`; fx avg `0.001` n `6`; index avg `0.0662` n `27`; metal avg `-0.0286` n `21`; unknown avg `0.6822` n `1184`
- 24h: commodity avg `-0.8422` n `13`; crypto_alt avg `0.4531` n `240`; crypto_major avg `-2.995` n `8`; equity avg `3.0291` n `169`; fx avg `0.0771` n `6`; index avg `0.058` n `27`; metal avg `-0.2866` n `21`; unknown avg `11.6844` n `1130`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.118`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1172`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1128`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1065`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1052`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1037`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0994`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.099`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0987`, n `668`, weak_sample_signal
- news_risk_score -> unknown_forward_1h_return_pct: corr `0.082`, n `668`, weak_sample_signal
