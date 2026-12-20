# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T11:22:32.276500+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0001` n `13`; crypto_alt avg `0.1453` n `240`; crypto_major avg `0.2279` n `8`; equity avg `0.0485` n `170`; fx avg `0.0015` n `6`; index avg `-0.0008` n `27`; metal avg `0.0017` n `21`; unknown avg `213.802` n `1289`
- 1h: commodity avg `-0.0064` n `13`; crypto_alt avg `-0.0008` n `240`; crypto_major avg `0.2348` n `8`; equity avg `0.0362` n `170`; fx avg `0.0135` n `6`; index avg `0.003` n `27`; metal avg `0.0009` n `21`; unknown avg `0.6666` n `1267`
- 4h: commodity avg `0.0124` n `13`; crypto_alt avg `-0.3876` n `240`; crypto_major avg `0.3438` n `8`; equity avg `-0.2089` n `170`; fx avg `0.0064` n `6`; index avg `-0.0134` n `27`; metal avg `0.0099` n `21`; unknown avg `1.0564` n `1228`
- 24h: commodity avg `0.0193` n `13`; crypto_alt avg `-1.2209` n `240`; crypto_major avg `-0.8887` n `8`; equity avg `-0.5655` n `170`; fx avg `-0.0015` n `6`; index avg `-0.0387` n `27`; metal avg `-0.0369` n `21`; unknown avg `0.5249` n `986`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1191`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0857`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0857`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0804`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0771`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0732`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0668`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0661`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.066`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0647`, n `668`, weak_sample_signal
