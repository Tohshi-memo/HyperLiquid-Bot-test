# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T14:52:45.990642+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-1.7654` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_index_leads_crypto: score `1.3775` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0716` n `13`; crypto_alt avg `-0.2665` n `240`; crypto_major avg `-0.1873` n `8`; equity avg `-0.7415` n `169`; fx avg `-0.0063` n `6`; index avg `-0.0726` n `27`; metal avg `0.0076` n `21`; unknown avg `0.1936` n `1281`
- 1h: commodity avg `-0.1462` n `13`; crypto_alt avg `-0.8176` n `240`; crypto_major avg `-0.9945` n `8`; equity avg `-0.495` n `169`; fx avg `-0.015` n `6`; index avg `-0.0708` n `27`; metal avg `-0.0929` n `21`; unknown avg `-0.3013` n `1267`
- 4h: commodity avg `0.3787` n `13`; crypto_alt avg `-0.7201` n `240`; crypto_major avg `-1.3748` n `8`; equity avg `0.3906` n `169`; fx avg `-0.0676` n `6`; index avg `0.0027` n `27`; metal avg `0.0262` n `21`; unknown avg `4.1596` n `1252`
- 24h: commodity avg `0.2553` n `13`; crypto_alt avg `-1.1286` n `240`; crypto_major avg `-2.8803` n `8`; equity avg `0.2863` n `169`; fx avg `0.022` n `6`; index avg `-0.1083` n `27`; metal avg `-0.5738` n `21`; unknown avg `44.9712` n `1148`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1266`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0978`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0778`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0736`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0714`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.065`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0625`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0597`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0506`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0496`, n `668`, weak_sample_signal
