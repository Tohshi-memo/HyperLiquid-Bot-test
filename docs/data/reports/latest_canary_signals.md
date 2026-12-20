# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T01:52:34.024536+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0019` n `13`; crypto_alt avg `-0.0847` n `240`; crypto_major avg `-0.0924` n `8`; equity avg `-0.0094` n `170`; fx avg `0.0013` n `6`; index avg `-0.0028` n `27`; metal avg `0.0003` n `21`; unknown avg `0.7472` n `1288`
- 1h: commodity avg `-0.0024` n `13`; crypto_alt avg `-0.4001` n `240`; crypto_major avg `-0.1618` n `8`; equity avg `-0.0159` n `170`; fx avg `0.0005` n `6`; index avg `-0.0014` n `27`; metal avg `-0.0028` n `21`; unknown avg `0.2441` n `1272`
- 4h: commodity avg `0.014` n `13`; crypto_alt avg `-0.3688` n `240`; crypto_major avg `-0.382` n `8`; equity avg `-0.0907` n `170`; fx avg `-0.0014` n `6`; index avg `-0.0111` n `27`; metal avg `-0.0108` n `21`; unknown avg `-0.2978` n `1232`
- 24h: commodity avg `-0.0556` n `13`; crypto_alt avg `0.0814` n `240`; crypto_major avg `0.0094` n `8`; equity avg `-0.2265` n `170`; fx avg `0.0019` n `6`; index avg `-0.0065` n `27`; metal avg `-0.0103` n `21`; unknown avg `4.8359` n `931`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1157`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0869`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0811`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0742`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0647`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0632`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0613`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.061`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0605`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0582`, n `668`, weak_sample_signal
