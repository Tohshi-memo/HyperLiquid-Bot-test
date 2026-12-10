# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T03:07:31.522912+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.3173` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0226` n `13`; crypto_alt avg `0.0649` n `240`; crypto_major avg `0.1431` n `8`; equity avg `0.0692` n `169`; fx avg `-0.0068` n `6`; index avg `0.0167` n `27`; metal avg `0.051` n `21`; unknown avg `0.009` n `1256`
- 1h: commodity avg `-0.0697` n `13`; crypto_alt avg `0.6171` n `240`; crypto_major avg `0.2628` n `8`; equity avg `0.5706` n `169`; fx avg `-0.0224` n `6`; index avg `0.0789` n `27`; metal avg `0.2264` n `21`; unknown avg `0.2744` n `1258`
- 4h: commodity avg `-0.2015` n `13`; crypto_alt avg `-0.2189` n `240`; crypto_major avg `-1.452` n `8`; equity avg `-1.7951` n `169`; fx avg `-0.0203` n `6`; index avg `-0.1347` n `27`; metal avg `-0.4309` n `21`; unknown avg `8.6684` n `1236`
- 24h: commodity avg `-0.2833` n `13`; crypto_alt avg `1.3785` n `240`; crypto_major avg `3.1687` n `8`; equity avg `2.4941` n `169`; fx avg `0.0774` n `6`; index avg `0.1379` n `27`; metal avg `0.0785` n `21`; unknown avg `152.5687` n `1006`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1457`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1247`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1075`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1049`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0958`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0893`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0877`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0867`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0817`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0761`, n `668`, weak_sample_signal
