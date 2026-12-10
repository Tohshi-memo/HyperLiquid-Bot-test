# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T10:07:29.750544+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.2753` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0374` n `13`; crypto_alt avg `0.0312` n `240`; crypto_major avg `0.0228` n `8`; equity avg `0.0243` n `169`; fx avg `-0.0067` n `6`; index avg `-0.0` n `27`; metal avg `0.0033` n `21`; unknown avg `0.6509` n `1254`
- 1h: commodity avg `0.1707` n `13`; crypto_alt avg `-0.2652` n `240`; crypto_major avg `0.2515` n `8`; equity avg `0.2298` n `169`; fx avg `0.0183` n `6`; index avg `0.016` n `27`; metal avg `0.0287` n `21`; unknown avg `0.5806` n `1258`
- 4h: commodity avg `-0.0651` n `13`; crypto_alt avg `-0.8341` n `240`; crypto_major avg `-1.3028` n `8`; equity avg `-0.2238` n `169`; fx avg `-0.0237` n `6`; index avg `-0.0275` n `27`; metal avg `-0.1785` n `21`; unknown avg `149.7225` n `1140`
- 24h: commodity avg `-0.1769` n `13`; crypto_alt avg `0.9641` n `240`; crypto_major avg `0.0921` n `8`; equity avg `2.0585` n `169`; fx avg `-0.0087` n `6`; index avg `0.0976` n `27`; metal avg `-0.208` n `21`; unknown avg `10.8421` n `1064`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1574`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1156`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1045`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0936`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0801`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0795`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0648`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.06`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0553`, n `668`, weak_sample_signal
