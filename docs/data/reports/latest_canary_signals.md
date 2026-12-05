# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T04:37:33.536199+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.08` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0197` n `13`; crypto_alt avg `0.4073` n `240`; crypto_major avg `0.424` n `8`; equity avg `-0.004` n `169`; fx avg `-0.0076` n `6`; index avg `-0.0078` n `27`; metal avg `-0.0088` n `21`; unknown avg `-0.1954` n `1270`
- 1h: commodity avg `-0.0333` n `13`; crypto_alt avg `0.683` n `240`; crypto_major avg `0.7782` n `8`; equity avg `-0.1337` n `169`; fx avg `-0.0363` n `6`; index avg `-0.0235` n `27`; metal avg `-0.025` n `21`; unknown avg `18.9374` n `1242`
- 4h: commodity avg `-0.0521` n `13`; crypto_alt avg `1.5571` n `240`; crypto_major avg `0.0715` n `8`; equity avg `0.759` n `169`; fx avg `0.0165` n `6`; index avg `0.0802` n `27`; metal avg `0.0697` n `21`; unknown avg `39.8313` n `1242`
- 24h: commodity avg `-0.7961` n `13`; crypto_alt avg `-11.1337` n `240`; crypto_major avg `-11.6344` n `8`; equity avg `-2.3045` n `169`; fx avg `0.0571` n `6`; index avg `-0.2504` n `27`; metal avg `0.7522` n `21`; unknown avg `-0.9891` n `1013`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1106`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1015`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1002`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0993`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0856`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0851`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0764`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0762`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0762`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0736`, n `668`, weak_sample_signal
