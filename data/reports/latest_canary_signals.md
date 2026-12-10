# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T11:07:29.036855+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.5941` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.5551` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0321` n `13`; crypto_alt avg `0.0258` n `240`; crypto_major avg `0.0072` n `8`; equity avg `0.1576` n `169`; fx avg `0.0036` n `6`; index avg `0.0076` n `27`; metal avg `0.0007` n `21`; unknown avg `0.252` n `1256`
- 1h: commodity avg `-0.1145` n `13`; crypto_alt avg `-0.0373` n `240`; crypto_major avg `0.0018` n `8`; equity avg `0.3634` n `169`; fx avg `0.0211` n `6`; index avg `0.0293` n `27`; metal avg `0.1282` n `21`; unknown avg `0.6391` n `1258`
- 4h: commodity avg `-0.1038` n `13`; crypto_alt avg `-1.2489` n `240`; crypto_major avg `-1.6302` n `8`; equity avg `-0.2098` n `169`; fx avg `0.0129` n `6`; index avg `-0.0361` n `27`; metal avg `-0.0751` n `21`; unknown avg `226.3973` n `1190`
- 24h: commodity avg `-0.236` n `13`; crypto_alt avg `0.587` n `240`; crypto_major avg `-0.4911` n `8`; equity avg `2.0774` n `169`; fx avg `0.0038` n `6`; index avg `0.1078` n `27`; metal avg `-0.0652` n `21`; unknown avg `81.4912` n `1070`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1498`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1088`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0991`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0913`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0789`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.077`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0754`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0659`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0617`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0543`, n `668`, weak_sample_signal
