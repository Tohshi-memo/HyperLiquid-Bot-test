# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T18:07:38.943815+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0264` n `13`; crypto_alt avg `0.4213` n `240`; crypto_major avg `0.4034` n `8`; equity avg `0.1478` n `169`; fx avg `0.0006` n `6`; index avg `0.0119` n `27`; metal avg `-0.0229` n `21`; unknown avg `2.2319` n `1252`
- 1h: commodity avg `-0.0499` n `13`; crypto_alt avg `0.5414` n `240`; crypto_major avg `0.372` n `8`; equity avg `-0.1618` n `169`; fx avg `-0.0042` n `6`; index avg `-0.0368` n `27`; metal avg `-0.1012` n `21`; unknown avg `2.0739` n `1254`
- 4h: commodity avg `-0.3964` n `13`; crypto_alt avg `0.4186` n `240`; crypto_major avg `0.5621` n `8`; equity avg `-0.9356` n `169`; fx avg `0.0173` n `6`; index avg `-0.0839` n `27`; metal avg `-0.1527` n `21`; unknown avg `-0.361` n `1238`
- 24h: commodity avg `-0.6835` n `13`; crypto_alt avg `0.378` n `240`; crypto_major avg `-0.5731` n `8`; equity avg `-3.7845` n `169`; fx avg `-0.0734` n `6`; index avg `-0.3232` n `27`; metal avg `-0.5614` n `21`; unknown avg `491.3034` n `1035`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1286`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1238`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1177`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1152`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1039`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0953`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0893`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0849`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0842`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0826`, n `668`, weak_sample_signal
