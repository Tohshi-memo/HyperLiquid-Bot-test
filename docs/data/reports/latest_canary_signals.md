# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T14:07:30.381112+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `2.6663` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-2.4983` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-2.4213` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `-1.5106` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0796` n `13`; crypto_alt avg `-0.0221` n `240`; crypto_major avg `-0.1774` n `8`; equity avg `0.2347` n `169`; fx avg `-0.02` n `6`; index avg `0.0311` n `27`; metal avg `-0.058` n `21`; unknown avg `-0.0656` n `1250`
- 1h: commodity avg `-0.0555` n `13`; crypto_alt avg `-0.0523` n `240`; crypto_major avg `-0.7637` n `8`; equity avg `0.0441` n `169`; fx avg `0.0086` n `6`; index avg `0.0015` n `27`; metal avg `-0.0118` n `21`; unknown avg `249.4097` n `1254`
- 4h: commodity avg `-0.2608` n `13`; crypto_alt avg `-1.5538` n `240`; crypto_major avg `-2.7591` n `8`; equity avg `-1.2485` n `169`; fx avg `0.0136` n `6`; index avg `-0.0928` n `27`; metal avg `-0.3378` n `21`; unknown avg `0.7635` n `1238`
- 24h: commodity avg `-0.2843` n `13`; crypto_alt avg `0.3397` n `240`; crypto_major avg `0.0685` n `8`; equity avg `-2.0317` n `169`; fx avg `-0.0748` n `6`; index avg `-0.1221` n `27`; metal avg `-0.3075` n `21`; unknown avg `1.6928` n `1021`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.121`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1169`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1168`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0972`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0952`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0929`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0884`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0876`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0827`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0822`, n `668`, weak_sample_signal
