# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T02:22:29.604092+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0032` n `13`; crypto_alt avg `-0.1576` n `240`; crypto_major avg `-0.2597` n `8`; equity avg `-0.043` n `170`; fx avg `-0.002` n `6`; index avg `-0.0027` n `27`; metal avg `-0.0021` n `21`; unknown avg `-0.1696` n `1284`
- 1h: commodity avg `-0.0145` n `13`; crypto_alt avg `-0.7014` n `240`; crypto_major avg `-0.5363` n `8`; equity avg `-0.0989` n `170`; fx avg `-0.0012` n `6`; index avg `-0.0037` n `27`; metal avg `-0.0088` n `21`; unknown avg `0.0585` n `1266`
- 4h: commodity avg `-0.011` n `13`; crypto_alt avg `-0.938` n `240`; crypto_major avg `-0.7587` n `8`; equity avg `-0.1168` n `170`; fx avg `-0.001` n `6`; index avg `-0.0152` n `27`; metal avg `-0.0184` n `21`; unknown avg `-0.4397` n `1234`
- 24h: commodity avg `-0.0547` n `13`; crypto_alt avg `-0.4832` n `240`; crypto_major avg `-0.4049` n `8`; equity avg `-0.205` n `170`; fx avg `-0.0003` n `6`; index avg `-0.0142` n `27`; metal avg `-0.0211` n `21`; unknown avg `4.8876` n `930`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1173`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0868`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0811`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0755`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.07`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0648`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0607`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0601`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0587`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0585`, n `668`, weak_sample_signal
