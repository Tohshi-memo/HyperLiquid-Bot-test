# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T10:37:29.362953+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0046` n `13`; crypto_alt avg `-0.5237` n `240`; crypto_major avg `-0.684` n `8`; equity avg `-0.3876` n `169`; fx avg `0.0032` n `6`; index avg `-0.0426` n `27`; metal avg `-0.1149` n `21`; unknown avg `-0.0921` n `1272`
- 1h: commodity avg `0.0134` n `13`; crypto_alt avg `-0.6522` n `240`; crypto_major avg `-0.957` n `8`; equity avg `-0.837` n `169`; fx avg `-0.0078` n `6`; index avg `-0.0774` n `27`; metal avg `-0.195` n `21`; unknown avg `0.2202` n `1260`
- 4h: commodity avg `-0.1685` n `13`; crypto_alt avg `-0.2296` n `240`; crypto_major avg `-0.2655` n `8`; equity avg `-0.1665` n `169`; fx avg `0.009` n `6`; index avg `0.0122` n `27`; metal avg `-0.0794` n `21`; unknown avg `336.2767` n `1078`
- 24h: commodity avg `0.003` n `13`; crypto_alt avg `3.3707` n `240`; crypto_major avg `4.1876` n `8`; equity avg `-0.6637` n `169`; fx avg `-0.073` n `6`; index avg `0.0245` n `27`; metal avg `-0.0407` n `21`; unknown avg `158.8376` n `1025`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1577`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1237`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1206`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.11`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1021`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0948`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0846`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0843`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.084`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0832`, n `668`, weak_sample_signal
