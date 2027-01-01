# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T18:37:29.625883+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0037` n `13`; crypto_alt avg `-0.0621` n `240`; crypto_major avg `0.0734` n `8`; equity avg `-0.0036` n `212`; fx avg `-0.0023` n `6`; index avg `0.0006` n `27`; metal avg `0.0277` n `21`; unknown avg `11.9924` n `1465`
- 1h: commodity avg `0.1482` n `13`; crypto_alt avg `-0.5946` n `240`; crypto_major avg `-0.4014` n `8`; equity avg `-0.0426` n `212`; fx avg `0.0039` n `6`; index avg `0.0011` n `27`; metal avg `0.0185` n `21`; unknown avg `3.4588` n `1431`
- 4h: commodity avg `0.1789` n `13`; crypto_alt avg `0.2815` n `240`; crypto_major avg `0.6189` n `8`; equity avg `0.0553` n `212`; fx avg `0.0077` n `6`; index avg `-0.0121` n `27`; metal avg `0.0472` n `21`; unknown avg `10.3736` n `1411`
- 24h: commodity avg `0.0296` n `13`; crypto_alt avg `2.0316` n `240`; crypto_major avg `1.5143` n `8`; equity avg `0.5841` n `212`; fx avg `0.0273` n `6`; index avg `0.0515` n `27`; metal avg `-0.1196` n `21`; unknown avg `0.2678` n `1052`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.148`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1428`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1416`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1384`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1262`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1256`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1222`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.117`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0948`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0925`, n `668`, weak_sample_signal
