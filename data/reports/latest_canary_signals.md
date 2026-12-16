# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T16:52:48.892806+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-2.5066` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `2.2295` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.9576` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `-1.8458` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0833` n `13`; crypto_alt avg `0.5465` n `240`; crypto_major avg `0.559` n `8`; equity avg `0.8327` n `169`; fx avg `0.0105` n `6`; index avg `0.0846` n `27`; metal avg `0.1223` n `21`; unknown avg `1.3304` n `1279`
- 1h: commodity avg `-0.0453` n `13`; crypto_alt avg `-0.2691` n `240`; crypto_major avg `-0.015` n `8`; equity avg `0.1588` n `169`; fx avg `-0.0125` n `6`; index avg `0.0488` n `27`; metal avg `-0.0` n `21`; unknown avg `-0.1986` n `1253`
- 4h: commodity avg `0.2475` n `13`; crypto_alt avg `-1.4681` n `240`; crypto_major avg `-2.2591` n `8`; equity avg `-0.4133` n `169`; fx avg `0.0085` n `6`; index avg `-0.0296` n `27`; metal avg `-0.3015` n `21`; unknown avg `-0.1676` n `1251`
- 24h: commodity avg `0.6921` n `13`; crypto_alt avg `-1.2681` n `240`; crypto_major avg `-2.9106` n `8`; equity avg `0.256` n `169`; fx avg `-0.0233` n `6`; index avg `-0.0042` n `27`; metal avg `-0.5853` n `21`; unknown avg `1.365` n `1146`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1637`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1479`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1017`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1009`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0842`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0839`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0707`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0568`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0555`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.05`, n `668`, weak_sample_signal
