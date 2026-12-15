# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T01:22:29.216977+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.2224` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0457` n `13`; crypto_alt avg `0.0899` n `240`; crypto_major avg `0.2607` n `8`; equity avg `-0.1948` n `169`; fx avg `0.03` n `6`; index avg `-0.0352` n `27`; metal avg `0.0007` n `21`; unknown avg `0.8395` n `1279`
- 1h: commodity avg `-0.0532` n `13`; crypto_alt avg `-0.134` n `240`; crypto_major avg `0.2785` n `8`; equity avg `-0.417` n `169`; fx avg `0.0372` n `6`; index avg `-0.0805` n `27`; metal avg `-0.0225` n `21`; unknown avg `0.2358` n `1263`
- 4h: commodity avg `-0.1512` n `13`; crypto_alt avg `-1.7153` n `240`; crypto_major avg `-1.2947` n `8`; equity avg `-0.4966` n `169`; fx avg `0.0722` n `6`; index avg `-0.0723` n `27`; metal avg `0.0572` n `21`; unknown avg `0.2205` n `1231`
- 24h: commodity avg `-0.4303` n `13`; crypto_alt avg `-3.9369` n `240`; crypto_major avg `-3.4688` n `8`; equity avg `-2.6081` n `169`; fx avg `0.0179` n `6`; index avg `-0.3074` n `27`; metal avg `-0.8569` n `21`; unknown avg `203.5138` n `985`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1699`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1435`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1256`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1214`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1179`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1117`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1092`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1083`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0993`, n `668`, weak_sample_signal
