# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T13:07:48.390891+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.1119` n `13`; crypto_alt avg `0.0079` n `240`; crypto_major avg `-0.2782` n `8`; equity avg `-0.2043` n `169`; fx avg `0.0127` n `6`; index avg `-0.0174` n `27`; metal avg `0.0484` n `21`; unknown avg `-0.066` n `1252`
- 1h: commodity avg `0.1082` n `13`; crypto_alt avg `-0.0443` n `240`; crypto_major avg `-0.4644` n `8`; equity avg `-0.0894` n `169`; fx avg `-0.0012` n `6`; index avg `-0.0007` n `27`; metal avg `-0.0481` n `21`; unknown avg `-0.2361` n `1244`
- 4h: commodity avg `0.1095` n `13`; crypto_alt avg `0.0496` n `240`; crypto_major avg `-0.0679` n `8`; equity avg `-0.6193` n `169`; fx avg `-0.0044` n `6`; index avg `-0.0454` n `27`; metal avg `-0.1979` n `21`; unknown avg `8.3235` n `1240`
- 24h: commodity avg `-0.3723` n `13`; crypto_alt avg `2.2041` n `240`; crypto_major avg `-0.3815` n `8`; equity avg `4.2557` n `169`; fx avg `0.0905` n `6`; index avg `0.1241` n `27`; metal avg `-0.0716` n `21`; unknown avg `9.9973` n `1130`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1171`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1105`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1013`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1003`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0999`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0981`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0893`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0887`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0871`, n `668`, weak_sample_signal
- news_risk_score -> unknown_forward_1h_return_pct: corr `0.069`, n `668`, weak_sample_signal
