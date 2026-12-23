# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T02:07:34.578716+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-3.2675` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `3.2422` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-3.1018` - Commodity perps and crypto are moving differently; check macro-linked stress.
- polymarket_volume_spike: score `2.89` - Polymarket crypto volume is unusually high.
- 4h_crypto_equity_divergence: score `-2.5564` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0123` n `13`; crypto_alt avg `-0.1685` n `240`; crypto_major avg `-0.5015` n `8`; equity avg `-0.0882` n `188`; fx avg `0.0029` n `6`; index avg `-0.0044` n `27`; metal avg `0.0116` n `21`; unknown avg `2.0377` n `1350`
- 1h: commodity avg `-0.031` n `13`; crypto_alt avg `-0.5904` n `240`; crypto_major avg `-0.9586` n `8`; equity avg `-0.5935` n `188`; fx avg `0.0485` n `6`; index avg `-0.0761` n `27`; metal avg `0.0249` n `21`; unknown avg `3.2033` n `1352`
- 4h: commodity avg `-0.167` n `13`; crypto_alt avg `-2.2895` n `240`; crypto_major avg `-3.2688` n `8`; equity avg `-0.7124` n `188`; fx avg `0.0103` n `6`; index avg `-0.0266` n `27`; metal avg `-0.0013` n `21`; unknown avg `3.5459` n `1340`
- 24h: commodity avg `0.6199` n `13`; crypto_alt avg `1.1323` n `240`; crypto_major avg `2.1981` n `8`; equity avg `-2.5661` n `188`; fx avg `0.0352` n `6`; index avg `-0.1803` n `27`; metal avg `-0.1947` n `21`; unknown avg `4.5085` n `1020`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1298`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1117`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1082`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.107`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.08`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0767`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0743`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `0.0563`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0485`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.048`, n `668`, weak_sample_signal
