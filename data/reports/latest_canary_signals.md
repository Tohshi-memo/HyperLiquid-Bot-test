# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T01:07:31.940891+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.0796` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0144` n `13`; crypto_alt avg `-0.0454` n `240`; crypto_major avg `0.0336` n `8`; equity avg `0.2387` n `168`; fx avg `-0.0253` n `6`; index avg `0.0282` n `27`; metal avg `0.0412` n `21`; unknown avg `1.1472` n `1247`
- 1h: commodity avg `0.0445` n `13`; crypto_alt avg `0.4081` n `240`; crypto_major avg `0.2441` n `8`; equity avg `0.6561` n `168`; fx avg `-0.0633` n `6`; index avg `0.0886` n `27`; metal avg `0.0639` n `21`; unknown avg `1.3491` n `1249`
- 4h: commodity avg `0.017` n `13`; crypto_alt avg `-0.5583` n `240`; crypto_major avg `-1.051` n `8`; equity avg `-0.0211` n `168`; fx avg `-0.0664` n `6`; index avg `0.0286` n `27`; metal avg `-0.1389` n `21`; unknown avg `47.2716` n `1155`
- 24h: commodity avg `0.0957` n `13`; crypto_alt avg `-0.3222` n `240`; crypto_major avg `-1.4602` n `8`; equity avg `-0.2447` n `168`; fx avg `-0.1271` n `6`; index avg `-0.1076` n `27`; metal avg `0.9091` n `21`; unknown avg `228.5528` n `986`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0894`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.079`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0635`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0592`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0576`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0575`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0508`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0488`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0435`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0423`, n `668`, weak_sample_signal
