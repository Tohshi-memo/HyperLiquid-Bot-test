# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T09:37:25.555509+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0188` n `13`; crypto_alt avg `0.15` n `240`; crypto_major avg `0.1009` n `8`; equity avg `-0.018` n `169`; fx avg `0.0033` n `6`; index avg `-0.0004` n `27`; metal avg `0.025` n `21`; unknown avg `0.241` n `1272`
- 1h: commodity avg `-0.0014` n `13`; crypto_alt avg `0.7954` n `240`; crypto_major avg `0.7693` n `8`; equity avg `0.1431` n `169`; fx avg `-0.0305` n `6`; index avg `0.0248` n `27`; metal avg `0.0367` n `21`; unknown avg `0.4819` n `1256`
- 4h: commodity avg `0.2302` n `13`; crypto_alt avg `1.2463` n `240`; crypto_major avg `0.6867` n `8`; equity avg `0.3116` n `169`; fx avg `-0.0007` n `6`; index avg `0.0405` n `27`; metal avg `0.0044` n `21`; unknown avg `43.0044` n `1186`
- 24h: commodity avg `-0.6369` n `13`; crypto_alt avg `0.8957` n `240`; crypto_major avg `-2.5341` n `8`; equity avg `2.5886` n `169`; fx avg `0.0882` n `6`; index avg `0.0011` n `27`; metal avg `-0.2613` n `21`; unknown avg `11.1472` n `1130`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1201`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1178`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1136`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.106`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1059`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1011`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0993`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0979`, n `668`, weak_sample_signal
- news_risk_score -> unknown_forward_1h_return_pct: corr `0.0804`, n `668`, weak_sample_signal
