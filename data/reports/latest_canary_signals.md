# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T09:52:29.305699+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-1.7336` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_metal_divergence: score `-1.5378` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.4664` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0247` n `13`; crypto_alt avg `-0.4099` n `240`; crypto_major avg `-0.3658` n `8`; equity avg `-0.2093` n `169`; fx avg `-0.0259` n `6`; index avg `-0.0229` n `27`; metal avg `-0.0084` n `21`; unknown avg `-0.0186` n `1267`
- 1h: commodity avg `-0.0998` n `13`; crypto_alt avg `0.4228` n `240`; crypto_major avg `0.3077` n `8`; equity avg `0.184` n `169`; fx avg `-0.0318` n `6`; index avg `0.0097` n `27`; metal avg `0.0407` n `21`; unknown avg `18.9418` n `1247`
- 4h: commodity avg `-0.2712` n `13`; crypto_alt avg `-0.746` n `240`; crypto_major avg `-1.4487` n `8`; equity avg `0.2849` n `169`; fx avg `0.0353` n `6`; index avg `0.0177` n `27`; metal avg `0.0891` n `21`; unknown avg `-0.6623` n `1149`
- 24h: commodity avg `-0.6061` n `13`; crypto_alt avg `0.2783` n `240`; crypto_major avg `-0.7675` n `8`; equity avg `-1.2247` n `169`; fx avg `-0.0129` n `6`; index avg `-0.2357` n `27`; metal avg `-0.6661` n `21`; unknown avg `436.3713` n `970`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1078`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.092`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0854`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0826`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0802`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0728`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.067`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0655`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.065`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.064`, n `668`, weak_sample_signal
