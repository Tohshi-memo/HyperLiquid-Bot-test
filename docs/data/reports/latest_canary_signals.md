# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T01:37:40.737725+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.92` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0734` n `13`; crypto_alt avg `-0.1415` n `240`; crypto_major avg `-0.1265` n `8`; equity avg `0.0105` n `169`; fx avg `0.0046` n `6`; index avg `0.0086` n `27`; metal avg `-0.0406` n `21`; unknown avg `0.007` n `1274`
- 1h: commodity avg `0.0742` n `13`; crypto_alt avg `-0.6356` n `240`; crypto_major avg `-0.3479` n `8`; equity avg `-0.3383` n `169`; fx avg `-0.0681` n `6`; index avg `-0.0203` n `27`; metal avg `-0.1608` n `21`; unknown avg `-0.1694` n `1258`
- 4h: commodity avg `-0.0073` n `13`; crypto_alt avg `-0.6023` n `240`; crypto_major avg `-0.3323` n `8`; equity avg `-0.5945` n `169`; fx avg `0.0078` n `6`; index avg `-0.0492` n `27`; metal avg `-0.1275` n `21`; unknown avg `61.8692` n `1186`
- 24h: commodity avg `0.3247` n `13`; crypto_alt avg `0.2709` n `240`; crypto_major avg `0.5706` n `8`; equity avg `0.1212` n `169`; fx avg `0.131` n `6`; index avg `0.1257` n `27`; metal avg `-0.4142` n `21`; unknown avg `1.0921` n `1080`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1644`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1323`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1168`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.1018`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0965`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0937`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0913`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0875`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0811`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0802`, n `668`, weak_sample_signal
