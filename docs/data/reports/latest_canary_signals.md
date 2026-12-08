# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T07:52:25.313574+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.1541` n `13`; crypto_alt avg `0.1166` n `240`; crypto_major avg `0.164` n `8`; equity avg `-0.0067` n `169`; fx avg `0.0044` n `6`; index avg `0.0004` n `27`; metal avg `-0.0171` n `21`; unknown avg `0.9769` n `1268`
- 1h: commodity avg `0.2701` n `13`; crypto_alt avg `-0.2918` n `240`; crypto_major avg `-0.4351` n `8`; equity avg `0.0216` n `169`; fx avg `0.0052` n `6`; index avg `0.0028` n `27`; metal avg `-0.0599` n `21`; unknown avg `0.9544` n `1254`
- 4h: commodity avg `0.2702` n `13`; crypto_alt avg `0.8197` n `240`; crypto_major avg `0.5872` n `8`; equity avg `0.6151` n `169`; fx avg `0.0441` n `6`; index avg `0.0888` n `27`; metal avg `-0.0804` n `21`; unknown avg `41.2056` n `1222`
- 24h: commodity avg `-0.766` n `13`; crypto_alt avg `0.6753` n `240`; crypto_major avg `-2.1796` n `8`; equity avg `3.2351` n `169`; fx avg `0.1427` n `6`; index avg `0.0432` n `27`; metal avg `-0.1532` n `21`; unknown avg `213.6266` n `1000`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1272`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1198`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1146`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1105`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1092`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1044`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.1002`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0958`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0958`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0855`, n `668`, weak_sample_signal
