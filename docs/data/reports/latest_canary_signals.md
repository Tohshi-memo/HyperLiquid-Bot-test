# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T09:52:28.256298+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0138` n `13`; crypto_alt avg `-0.2609` n `240`; crypto_major avg `-0.3938` n `8`; equity avg `-0.177` n `170`; fx avg `0.0207` n `6`; index avg `-0.0177` n `27`; metal avg `-0.0087` n `21`; unknown avg `0.9383` n `1277`
- 1h: commodity avg `-0.0442` n `13`; crypto_alt avg `-0.4644` n `240`; crypto_major avg `-0.3731` n `8`; equity avg `0.2011` n `170`; fx avg `0.0367` n `6`; index avg `0.023` n `27`; metal avg `-0.1714` n `21`; unknown avg `-0.1489` n `1245`
- 4h: commodity avg `-0.2858` n `13`; crypto_alt avg `-0.4549` n `240`; crypto_major avg `-0.2677` n `8`; equity avg `0.9419` n `170`; fx avg `0.0697` n `6`; index avg `0.1096` n `27`; metal avg `-0.1764` n `21`; unknown avg `-0.2332` n `1147`
- 24h: commodity avg `-0.3145` n `13`; crypto_alt avg `0.5125` n `240`; crypto_major avg `-0.6966` n `8`; equity avg `1.1181` n `170`; fx avg `0.0001` n `6`; index avg `0.1788` n `27`; metal avg `-0.235` n `21`; unknown avg `279.9521` n `1112`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1389`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.12`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1183`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1112`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1077`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1027`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0966`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0957`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0807`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0767`, n `668`, weak_sample_signal
