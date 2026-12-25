# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T09:37:35.117639+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0093` n `13`; crypto_alt avg `0.1266` n `240`; crypto_major avg `0.1136` n `8`; equity avg `-0.0241` n `198`; fx avg `-0.0047` n `6`; index avg `-0.0021` n `27`; metal avg `0.0003` n `21`; unknown avg `0.4602` n `1368`
- 1h: commodity avg `-0.0504` n `13`; crypto_alt avg `0.1778` n `240`; crypto_major avg `0.3365` n `8`; equity avg `-0.0706` n `198`; fx avg `-0.0033` n `6`; index avg `-0.0127` n `27`; metal avg `0.0006` n `21`; unknown avg `0.7736` n `1344`
- 4h: commodity avg `0.0045` n `13`; crypto_alt avg `0.4705` n `240`; crypto_major avg `0.4583` n `8`; equity avg `-0.1162` n `198`; fx avg `0.0103` n `6`; index avg `-0.0374` n `27`; metal avg `0.0099` n `21`; unknown avg `16.049` n `1274`
- 24h: commodity avg `-0.2302` n `13`; crypto_alt avg `1.5102` n `240`; crypto_major avg `1.7209` n `8`; equity avg `0.1748` n `198`; fx avg `0.068` n `6`; index avg `-0.0187` n `27`; metal avg `-0.0323` n `21`; unknown avg `-0.5987` n `1116`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1354`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0963`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0846`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0756`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0734`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0733`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0715`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0694`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0662`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0608`, n `668`, weak_sample_signal
