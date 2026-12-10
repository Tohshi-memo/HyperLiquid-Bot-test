# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T09:07:26.561652+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.5743` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_index_leads_crypto: score `1.354` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0006` n `13`; crypto_alt avg `-0.1096` n `240`; crypto_major avg `-0.1003` n `8`; equity avg `0.1286` n `169`; fx avg `0.007` n `6`; index avg `0.0268` n `27`; metal avg `-0.014` n `21`; unknown avg `0.2651` n `1258`
- 1h: commodity avg `-0.0542` n `13`; crypto_alt avg `-0.9611` n `240`; crypto_major avg `-1.3923` n `8`; equity avg `-0.5343` n `169`; fx avg `0.0077` n `6`; index avg `-0.0383` n `27`; metal avg `-0.0928` n `21`; unknown avg `0.5534` n `1214`
- 4h: commodity avg `-0.2183` n `13`; crypto_alt avg `-0.5319` n `240`; crypto_major avg `-1.6186` n `8`; equity avg `-0.597` n `169`; fx avg `-0.0337` n `6`; index avg `-0.0443` n `27`; metal avg `-0.3682` n `21`; unknown avg `262.1135` n `1126`
- 24h: commodity avg `-0.3764` n `13`; crypto_alt avg `0.8726` n `240`; crypto_major avg `-0.2837` n `8`; equity avg `1.4932` n `169`; fx avg `-0.0152` n `6`; index avg `0.058` n `27`; metal avg `-0.201` n `21`; unknown avg `53.1762` n `1068`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1425`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1182`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1064`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0949`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0926`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0904`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0834`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0674`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0651`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0605`, n `668`, weak_sample_signal
