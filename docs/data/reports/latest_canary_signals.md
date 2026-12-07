# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T09:52:25.573083+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0638` n `13`; crypto_alt avg `0.0161` n `240`; crypto_major avg `-0.0909` n `8`; equity avg `-0.2119` n `169`; fx avg `-0.0136` n `6`; index avg `-0.0203` n `27`; metal avg `-0.122` n `21`; unknown avg `-0.0222` n `1272`
- 1h: commodity avg `-0.1534` n `13`; crypto_alt avg `-0.0156` n `240`; crypto_major avg `-0.1727` n `8`; equity avg `0.0999` n `169`; fx avg `-0.0098` n `6`; index avg `0.0392` n `27`; metal avg `-0.0942` n `21`; unknown avg `1.1387` n `1258`
- 4h: commodity avg `-0.1661` n `13`; crypto_alt avg `1.0441` n `240`; crypto_major avg `1.5151` n `8`; equity avg `0.5966` n `169`; fx avg `0.0115` n `6`; index avg `0.0895` n `27`; metal avg `0.1133` n `21`; unknown avg `4.5211` n `1060`
- 24h: commodity avg `0.0506` n `13`; crypto_alt avg `4.7206` n `240`; crypto_major avg `5.8474` n `8`; equity avg `0.1435` n `169`; fx avg `-0.0916` n `6`; index avg `0.0978` n `27`; metal avg `0.0194` n `21`; unknown avg `1.9135` n `985`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1563`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1264`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1225`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1107`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.109`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0988`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.088`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0839`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0838`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0825`, n `668`, weak_sample_signal
