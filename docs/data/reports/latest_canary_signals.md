# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T07:37:32.612687+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0022` n `13`; crypto_alt avg `-0.0286` n `240`; crypto_major avg `0.009` n `8`; equity avg `0.0222` n `170`; fx avg `0.0` n `6`; index avg `0.0029` n `27`; metal avg `-0.0014` n `21`; unknown avg `0.6773` n `1288`
- 1h: commodity avg `-0.0209` n `13`; crypto_alt avg `-0.1428` n `240`; crypto_major avg `-0.2428` n `8`; equity avg `-0.048` n `170`; fx avg `0.0031` n `6`; index avg `0.0017` n `27`; metal avg `-0.0042` n `21`; unknown avg `0.4451` n `1268`
- 4h: commodity avg `-0.02` n `13`; crypto_alt avg `0.2669` n `240`; crypto_major avg `0.2015` n `8`; equity avg `0.061` n `170`; fx avg `-0.0292` n `6`; index avg `0.0097` n `27`; metal avg `0.0025` n `21`; unknown avg `-0.0286` n `1224`
- 24h: commodity avg `0.036` n `13`; crypto_alt avg `-0.7127` n `240`; crypto_major avg `-0.9236` n `8`; equity avg `-0.3717` n `170`; fx avg `-0.026` n `6`; index avg `-0.0275` n `27`; metal avg `-0.0403` n `21`; unknown avg `5.2166` n `920`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.12`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0855`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.081`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.08`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0746`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0666`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0656`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0634`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0625`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0616`, n `668`, weak_sample_signal
