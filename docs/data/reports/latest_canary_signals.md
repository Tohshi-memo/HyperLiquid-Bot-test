# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T15:37:40.619737+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0809` n `13`; crypto_alt avg `-0.2426` n `240`; crypto_major avg `-0.2285` n `8`; equity avg `0.0998` n `187`; fx avg `-0.0259` n `6`; index avg `0.015` n `27`; metal avg `0.0022` n `21`; unknown avg `0.423` n `1295`
- 1h: commodity avg `0.0036` n `13`; crypto_alt avg `-0.3568` n `240`; crypto_major avg `0.0317` n `8`; equity avg `-0.4149` n `186`; fx avg `-0.009` n `6`; index avg `-0.0324` n `27`; metal avg `-0.0745` n `21`; unknown avg `-0.1051` n `1273`
- 4h: commodity avg `0.1309` n `13`; crypto_alt avg `-0.7802` n `240`; crypto_major avg `-0.4264` n `8`; equity avg `-1.2407` n `186`; fx avg `0.0243` n `6`; index avg `-0.1254` n `27`; metal avg `-0.2296` n `21`; unknown avg `1.0717` n `1259`
- 24h: commodity avg `0.1588` n `13`; crypto_alt avg `-3.4924` n `240`; crypto_major avg `-2.3994` n `8`; equity avg `-0.0908` n `186`; fx avg `-0.0961` n `6`; index avg `0.007` n `27`; metal avg `-0.2462` n `21`; unknown avg `0.3747` n `859`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1252`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0895`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0852`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0778`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0764`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0747`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0707`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.068`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0597`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0569`, n `668`, weak_sample_signal
