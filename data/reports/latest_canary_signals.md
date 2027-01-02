# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T03:07:32.761020+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.02` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0372` n `13`; crypto_alt avg `0.3052` n `240`; crypto_major avg `0.1893` n `8`; equity avg `0.0395` n `212`; fx avg `0.0051` n `6`; index avg `0.0012` n `27`; metal avg `0.0095` n `21`; unknown avg `1.0455` n `1483`
- 1h: commodity avg `-0.1821` n `13`; crypto_alt avg `-0.401` n `240`; crypto_major avg `-0.2468` n `8`; equity avg `0.0338` n `212`; fx avg `-0.0001` n `6`; index avg `0.0142` n `27`; metal avg `-0.0204` n `21`; unknown avg `34.366` n `1475`
- 4h: commodity avg `0.2813` n `13`; crypto_alt avg `-1.3267` n `240`; crypto_major avg `-0.6407` n `8`; equity avg `-0.1437` n `212`; fx avg `-0.0113` n `6`; index avg `-0.0444` n `27`; metal avg `-0.1348` n `21`; unknown avg `3.0083` n `1441`
- 24h: commodity avg `1.1278` n `13`; crypto_alt avg `-3.3814` n `240`; crypto_major avg `-3.1801` n `8`; equity avg `-1.0191` n `212`; fx avg `-0.0498` n `6`; index avg `-0.1572` n `27`; metal avg `-0.1957` n `21`; unknown avg `1.9634` n `1121`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.1861`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1386`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1355`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1263`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.126`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1257`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1173`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1117`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1115`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1114`, n `668`, weak_sample_signal
