# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T02:07:24.862919+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.95` - Polymarket crypto volume is unusually high.
- 4h_commodity_crypto_divergence: score `-2.0514` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `1.0895` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0307` n `13`; crypto_alt avg `0.1292` n `240`; crypto_major avg `0.1757` n `8`; equity avg `-0.0252` n `212`; fx avg `0.0021` n `6`; index avg `0.0013` n `27`; metal avg `-0.0078` n `21`; unknown avg `2.709` n `1477`
- 1h: commodity avg `0.3207` n `13`; crypto_alt avg `0.1801` n `240`; crypto_major avg `0.4024` n `8`; equity avg `0.1129` n `212`; fx avg `0.0003` n `6`; index avg `0.0055` n `27`; metal avg `-0.0414` n `21`; unknown avg `2.8043` n `1475`
- 4h: commodity avg `0.831` n `13`; crypto_alt avg `-2.0749` n `240`; crypto_major avg `-1.2204` n `8`; equity avg `-0.65` n `212`; fx avg `-0.0176` n `6`; index avg `-0.1309` n `27`; metal avg `-0.1428` n `21`; unknown avg `3.9566` n `1447`
- 24h: commodity avg `1.2911` n `13`; crypto_alt avg `-2.5903` n `240`; crypto_major avg `-2.5659` n `8`; equity avg `-0.9716` n `212`; fx avg `-0.0351` n `6`; index avg `-0.1621` n `27`; metal avg `-0.1386` n `21`; unknown avg `2.8162` n `1125`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.1914`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1372`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1302`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1252`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1206`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1199`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1187`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1161`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1158`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1029`, n `668`, weak_sample_signal
