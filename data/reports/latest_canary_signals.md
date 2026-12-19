# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T11:52:30.584065+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0023` n `13`; crypto_alt avg `-0.0414` n `240`; crypto_major avg `0.0022` n `8`; equity avg `-0.0097` n `170`; fx avg `0.001` n `6`; index avg `0.0011` n `27`; metal avg `-0.004` n `21`; unknown avg `0.5354` n `1286`
- 1h: commodity avg `-0.0072` n `13`; crypto_alt avg `0.0976` n `240`; crypto_major avg `0.2373` n `8`; equity avg `0.013` n `170`; fx avg `0.001` n `6`; index avg `-0.004` n `27`; metal avg `0.0043` n `21`; unknown avg `0.7017` n `1266`
- 4h: commodity avg `-0.011` n `13`; crypto_alt avg `-0.0882` n `240`; crypto_major avg `-0.0402` n `8`; equity avg `-0.0821` n `170`; fx avg `0.003` n `6`; index avg `-0.011` n `27`; metal avg `0.0106` n `21`; unknown avg `4.4982` n `1170`
- 24h: commodity avg `0.0592` n `13`; crypto_alt avg `4.5495` n `240`; crypto_major avg `6.0419` n `8`; equity avg `2.9584` n `170`; fx avg `-0.0734` n `6`; index avg `0.2065` n `27`; metal avg `0.2949` n `21`; unknown avg `19.0139` n `959`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1128`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.088`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0815`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0798`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0756`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0736`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0723`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0715`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0664`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0658`, n `668`, weak_sample_signal
