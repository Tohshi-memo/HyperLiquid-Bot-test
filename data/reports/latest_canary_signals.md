# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T08:52:28.223733+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.5078` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_index_leads_crypto: score `1.3294` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0469` n `13`; crypto_alt avg `-0.4393` n `240`; crypto_major avg `-0.6106` n `8`; equity avg `-0.2097` n `169`; fx avg `0.0055` n `6`; index avg `-0.011` n `27`; metal avg `-0.0351` n `21`; unknown avg `-0.1307` n `1276`
- 1h: commodity avg `-0.0794` n `13`; crypto_alt avg `-0.833` n `240`; crypto_major avg `-1.404` n `8`; equity avg `-0.7012` n `169`; fx avg `-0.0334` n `6`; index avg `-0.0746` n `27`; metal avg `-0.1416` n `21`; unknown avg `0.78` n `1214`
- 4h: commodity avg `-0.226` n `13`; crypto_alt avg `-0.399` n `240`; crypto_major avg `-1.6234` n `8`; equity avg `-1.0688` n `169`; fx avg `-0.0317` n `6`; index avg `-0.1156` n `27`; metal avg `-0.35` n `21`; unknown avg `365.0717` n `1124`
- 24h: commodity avg `-0.4698` n `13`; crypto_alt avg `0.8707` n `240`; crypto_major avg `-0.2783` n `8`; equity avg `1.3782` n `169`; fx avg `-0.0221` n `6`; index avg `0.0395` n `27`; metal avg `-0.1985` n `21`; unknown avg `47.9533` n `1048`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1406`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1182`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1064`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0948`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0922`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0902`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0858`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0683`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0649`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.062`, n `668`, weak_sample_signal
