# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T10:22:23.877521+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0126` n `13`; crypto_alt avg `0.0309` n `240`; crypto_major avg `0.2309` n `8`; equity avg `0.1386` n `169`; fx avg `0.0103` n `6`; index avg `0.0229` n `27`; metal avg `0.0135` n `21`; unknown avg `157.74` n `1270`
- 1h: commodity avg `-0.0489` n `13`; crypto_alt avg `-0.3264` n `240`; crypto_major avg `-0.4106` n `8`; equity avg `-0.5717` n `169`; fx avg `-0.0158` n `6`; index avg `-0.0406` n `27`; metal avg `-0.1125` n `21`; unknown avg `4.0831` n `1256`
- 4h: commodity avg `-0.2056` n `13`; crypto_alt avg `0.5828` n `240`; crypto_major avg `0.6325` n `8`; equity avg `0.2612` n `169`; fx avg `-0.0113` n `6`; index avg `0.0759` n `27`; metal avg `0.0478` n `21`; unknown avg `151.3101` n `1076`
- 24h: commodity avg `0.0` n `13`; crypto_alt avg `3.8294` n `240`; crypto_major avg `4.7302` n `8`; equity avg `-0.2475` n `169`; fx avg `-0.0905` n `6`; index avg `0.072` n `27`; metal avg `0.0656` n `21`; unknown avg `158.539` n `1029`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1572`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1237`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1207`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1113`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1041`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0967`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0856`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0849`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0843`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0837`, n `668`, weak_sample_signal
