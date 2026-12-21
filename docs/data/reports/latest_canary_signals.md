# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T14:52:41.520219+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0148` n `13`; crypto_alt avg `-0.1166` n `240`; crypto_major avg `-0.0751` n `8`; equity avg `-0.3425` n `186`; fx avg `0.0171` n `6`; index avg `-0.0302` n `27`; metal avg `0.0162` n `21`; unknown avg `0.2093` n `1293`
- 1h: commodity avg `0.008` n `13`; crypto_alt avg `-0.2031` n `240`; crypto_major avg `-0.1637` n `8`; equity avg `-0.5776` n `186`; fx avg `0.0199` n `6`; index avg `0.0028` n `27`; metal avg `0.0403` n `21`; unknown avg `1.0453` n `1271`
- 4h: commodity avg `0.2088` n `13`; crypto_alt avg `-0.7841` n `240`; crypto_major avg `-0.5912` n `8`; equity avg `-1.3368` n `186`; fx avg `0.0394` n `6`; index avg `-0.1196` n `27`; metal avg `-0.1522` n `21`; unknown avg `0.661` n `1239`
- 24h: commodity avg `0.1728` n `13`; crypto_alt avg `-3.1287` n `240`; crypto_major avg `-2.0447` n `8`; equity avg `0.0465` n `186`; fx avg `-0.0675` n `6`; index avg `0.0085` n `27`; metal avg `-0.1597` n `21`; unknown avg `-0.5517` n `861`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1233`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.089`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0742`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0723`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0711`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0698`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0672`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0654`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0575`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0561`, n `668`, weak_sample_signal
