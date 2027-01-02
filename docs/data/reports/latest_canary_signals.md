# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T22:52:50.176326+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.19` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0254` n `13`; crypto_alt avg `-0.0907` n `240`; crypto_major avg `-0.153` n `8`; equity avg `-0.032` n `212`; fx avg `-0.0015` n `6`; index avg `-0.0022` n `27`; metal avg `-0.0035` n `21`; unknown avg `0.4688` n `1546`
- 1h: commodity avg `0.1573` n `13`; crypto_alt avg `-0.0651` n `240`; crypto_major avg `-0.006` n `8`; equity avg `0.0081` n `212`; fx avg `-0.0007` n `6`; index avg `0.0036` n `27`; metal avg `0.0187` n `21`; unknown avg `0.1358` n `1484`
- 4h: commodity avg `0.3427` n `13`; crypto_alt avg `-0.4131` n `240`; crypto_major avg `-0.006` n `8`; equity avg `0.0366` n `212`; fx avg `-0.0077` n `6`; index avg `0.0187` n `27`; metal avg `0.0066` n `21`; unknown avg `5.4604` n `1284`
- 24h: commodity avg `1.9434` n `13`; crypto_alt avg `-2.0012` n `240`; crypto_major avg `-1.1152` n `8`; equity avg `-1.5078` n `212`; fx avg `-0.0363` n `6`; index avg `-0.2214` n `27`; metal avg `-0.136` n `21`; unknown avg `158.4409` n `1033`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.235`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1696`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1531`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1477`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1432`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.13`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1236`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1195`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1047`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1`, n `668`, weak_sample_signal
