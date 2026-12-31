# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T16:52:32.430156+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-3.5427` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-3.2411` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `3.2074` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-2.3955` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- polymarket_volume_spike: score `2.25` - Polymarket crypto volume is unusually high.
- 1h_index_leads_crypto: score `1.2373` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.086` n `13`; crypto_alt avg `0.0055` n `240`; crypto_major avg `-0.0275` n `8`; equity avg `-0.0265` n `212`; fx avg `-0.0032` n `6`; index avg `-0.007` n `27`; metal avg `-0.0223` n `21`; unknown avg `0.6601` n `1502`
- 1h: commodity avg `-0.2197` n `13`; crypto_alt avg `-0.6781` n `240`; crypto_major avg `-1.2805` n `8`; equity avg `-0.3216` n `212`; fx avg `-0.0305` n `6`; index avg `-0.0432` n `27`; metal avg `-0.1528` n `21`; unknown avg `4.5193` n `1456`
- 4h: commodity avg `-0.0486` n `13`; crypto_alt avg `-3.0036` n `240`; crypto_major avg `-3.2897` n `8`; equity avg `-0.8942` n `212`; fx avg `-0.063` n `6`; index avg `-0.0823` n `27`; metal avg `0.253` n `21`; unknown avg `10.5014` n `1456`
- 24h: commodity avg `0.9596` n `13`; crypto_alt avg `-0.5328` n `240`; crypto_major avg `0.7128` n `8`; equity avg `-1.493` n `212`; fx avg `-0.1428` n `6`; index avg `-0.1683` n `27`; metal avg `1.3672` n `21`; unknown avg `2.3744` n `1079`

## Correlations

- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1423`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1329`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1318`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1267`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1248`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1109`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1064`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.104`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1005`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.096`, n `668`, weak_sample_signal
