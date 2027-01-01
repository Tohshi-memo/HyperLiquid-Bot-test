# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T05:52:28.813609+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.52` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0082` n `13`; crypto_alt avg `-0.0016` n `240`; crypto_major avg `0.0208` n `8`; equity avg `0.0137` n `212`; fx avg `0.0014` n `6`; index avg `-0.0007` n `27`; metal avg `0.0018` n `21`; unknown avg `0.1924` n `1501`
- 1h: commodity avg `0.013` n `13`; crypto_alt avg `-0.0756` n `240`; crypto_major avg `-0.0054` n `8`; equity avg `0.0454` n `212`; fx avg `0.0009` n `6`; index avg `0.0053` n `27`; metal avg `-0.0066` n `21`; unknown avg `0.4357` n `1479`
- 4h: commodity avg `-0.033` n `13`; crypto_alt avg `0.3465` n `240`; crypto_major avg `0.1476` n `8`; equity avg `0.2459` n `212`; fx avg `0.0121` n `6`; index avg `0.0361` n `27`; metal avg `0.045` n `21`; unknown avg `1.7116` n `1455`
- 24h: commodity avg `0.3831` n `13`; crypto_alt avg `-2.3611` n `240`; crypto_major avg `-2.5374` n `8`; equity avg `-1.1097` n `212`; fx avg `0.0249` n `6`; index avg `-0.1166` n `27`; metal avg `-0.0509` n `21`; unknown avg `0.5302` n `1065`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1423`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.14`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1358`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1254`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1243`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1232`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.123`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1171`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0914`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0908`, n `668`, weak_sample_signal
