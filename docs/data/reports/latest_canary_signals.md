# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T04:07:32.431644+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-1.7555` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_index_leads_crypto: score `1.1052` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0598` n `13`; crypto_alt avg `0.1097` n `240`; crypto_major avg `0.0409` n `8`; equity avg `0.0573` n `170`; fx avg `-0.0172` n `6`; index avg `0.0036` n `27`; metal avg `0.0047` n `21`; unknown avg `0.1058` n `1257`
- 1h: commodity avg `0.0566` n `13`; crypto_alt avg `0.0496` n `240`; crypto_major avg `-0.196` n `8`; equity avg `0.1754` n `170`; fx avg `-0.0333` n `6`; index avg `-0.0021` n `27`; metal avg `0.0424` n `21`; unknown avg `0.0043` n `1257`
- 4h: commodity avg `0.1518` n `13`; crypto_alt avg `-0.5112` n `240`; crypto_major avg `-1.0719` n `8`; equity avg `0.6836` n `170`; fx avg `-0.0892` n `6`; index avg `0.0333` n `27`; metal avg `-0.1496` n `21`; unknown avg `1.2765` n `1241`
- 24h: commodity avg `0.0935` n `13`; crypto_alt avg `-1.9397` n `240`; crypto_major avg `-1.1407` n `8`; equity avg `0.6035` n `170`; fx avg `-0.1061` n `6`; index avg `0.0467` n `27`; metal avg `0.1157` n `21`; unknown avg `1.2182` n `982`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1128`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0852`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.082`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0731`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0726`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0689`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0672`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.066`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.062`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0603`, n `668`, weak_sample_signal
