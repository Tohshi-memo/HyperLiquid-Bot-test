# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T02:12:54.062296+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-3.169` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `3.117` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-2.9686` - Commodity perps and crypto are moving differently; check macro-linked stress.
- polymarket_volume_spike: score `2.89` - Polymarket crypto volume is unusually high.
- 4h_crypto_equity_divergence: score `-2.2511` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0389` n `13`; crypto_alt avg `-0.0531` n `240`; crypto_major avg `-0.3912` n `8`; equity avg `-0.2893` n `188`; fx avg `0.0106` n `6`; index avg `-0.023` n `27`; metal avg `0.0198` n `21`; unknown avg `1.6703` n `1352`
- 1h: commodity avg `-0.0576` n `13`; crypto_alt avg `-0.4758` n `240`; crypto_major avg `-0.8488` n `8`; equity avg `-0.7922` n `188`; fx avg `0.0562` n `6`; index avg `-0.0945` n `27`; metal avg `0.0331` n `21`; unknown avg `2.8087` n `1352`
- 4h: commodity avg `-0.1935` n `13`; crypto_alt avg `-2.1776` n `240`; crypto_major avg `-3.1621` n `8`; equity avg `-0.911` n `188`; fx avg `0.018` n `6`; index avg `-0.0451` n `27`; metal avg `0.0069` n `21`; unknown avg `3.2802` n `1340`
- 24h: commodity avg `0.5927` n `13`; crypto_alt avg `1.2503` n `240`; crypto_major avg `2.3119` n `8`; equity avg `-2.7551` n `188`; fx avg `0.0429` n `6`; index avg `-0.1986` n `27`; metal avg `-0.1866` n `21`; unknown avg `4.6335` n `1020`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1277`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1143`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1056`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1056`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0797`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0748`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0743`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `0.0569`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0498`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0491`, n `668`, weak_sample_signal
