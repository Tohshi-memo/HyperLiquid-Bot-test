# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T02:07:27.632548+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.0557` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.1248` n `13`; crypto_alt avg `0.3526` n `240`; crypto_major avg `0.3731` n `8`; equity avg `0.3944` n `169`; fx avg `0.0033` n `6`; index avg `0.0644` n `27`; metal avg `0.0495` n `21`; unknown avg `1.5254` n `1258`
- 1h: commodity avg `-0.0642` n `13`; crypto_alt avg `-0.6541` n `240`; crypto_major avg `-0.7876` n `8`; equity avg `-1.438` n `169`; fx avg `0.0389` n `6`; index avg `-0.1141` n `27`; metal avg `-0.4465` n `21`; unknown avg `6.6974` n `1258`
- 4h: commodity avg `-0.1292` n `13`; crypto_alt avg `-0.6476` n `240`; crypto_major avg `-1.2765` n `8`; equity avg `-1.971` n `169`; fx avg `0.0113` n `6`; index avg `-0.2208` n `27`; metal avg `-0.789` n `21`; unknown avg `7.762` n `1196`
- 24h: commodity avg `-0.3431` n `13`; crypto_alt avg `-0.0068` n `240`; crypto_major avg `1.7715` n `8`; equity avg `1.0025` n `169`; fx avg `0.0979` n `6`; index avg `-0.0161` n `27`; metal avg `-0.0122` n `21`; unknown avg `152.6125` n `1006`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1461`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1254`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1057`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1049`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0936`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.091`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0895`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0865`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0814`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.076`, n `668`, weak_sample_signal
