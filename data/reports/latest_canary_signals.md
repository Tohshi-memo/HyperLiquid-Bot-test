# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T17:52:32.029710+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0569` n `13`; crypto_alt avg `-0.1704` n `240`; crypto_major avg `-0.1004` n `8`; equity avg `0.0038` n `212`; fx avg `-0.0017` n `6`; index avg `0.0007` n `27`; metal avg `0.0026` n `21`; unknown avg `3.5872` n `1499`
- 1h: commodity avg `0.0741` n `13`; crypto_alt avg `0.1535` n `240`; crypto_major avg `0.4404` n `8`; equity avg `0.0925` n `212`; fx avg `-0.0109` n `6`; index avg `0.0088` n `27`; metal avg `-0.0121` n `21`; unknown avg `3.6916` n `1475`
- 4h: commodity avg `0.0928` n `13`; crypto_alt avg `-0.0563` n `240`; crypto_major avg `-0.0087` n `8`; equity avg `-0.0778` n `212`; fx avg `0.0104` n `6`; index avg `-0.0301` n `27`; metal avg `0.0146` n `21`; unknown avg `6.9342` n `1455`
- 24h: commodity avg `-0.0202` n `13`; crypto_alt avg `2.6771` n `240`; crypto_major avg `1.9091` n `8`; equity avg `0.8456` n `212`; fx avg `0.0306` n `6`; index avg `0.0854` n `27`; metal avg `-0.0462` n `21`; unknown avg `0.305` n `1058`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1545`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1454`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1439`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1401`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1306`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1265`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1218`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.117`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0984`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0935`, n `668`, weak_sample_signal
