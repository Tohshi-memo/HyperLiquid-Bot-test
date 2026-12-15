# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T06:37:28.474564+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-1.7565` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_metal_divergence: score `-1.6315` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.4532` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0464` n `13`; crypto_alt avg `0.1643` n `240`; crypto_major avg `0.0369` n `8`; equity avg `0.0382` n `169`; fx avg `0.0092` n `6`; index avg `0.0116` n `27`; metal avg `0.0203` n `21`; unknown avg `0.0548` n `1274`
- 1h: commodity avg `0.0848` n `13`; crypto_alt avg `-0.35` n `240`; crypto_major avg `-0.2642` n `8`; equity avg `0.2689` n `169`; fx avg `0.0399` n `6`; index avg `0.0309` n `27`; metal avg `0.0342` n `21`; unknown avg `0.1002` n `1239`
- 4h: commodity avg `0.2819` n `13`; crypto_alt avg `-0.4439` n `240`; crypto_major avg `-1.4079` n `8`; equity avg `0.3486` n `169`; fx avg `0.1293` n `6`; index avg `0.0453` n `27`; metal avg `0.2236` n `21`; unknown avg `0.8747` n `1209`
- 24h: commodity avg `-0.3384` n `13`; crypto_alt avg `-4.9416` n `240`; crypto_major avg `-5.0225` n `8`; equity avg `-1.2979` n `169`; fx avg `0.1241` n `6`; index avg `-0.1732` n `27`; metal avg `-0.2506` n `21`; unknown avg `260.9046` n `965`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1563`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1377`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1302`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1242`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1167`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1133`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1083`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1078`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.104`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0979`, n `668`, weak_sample_signal
