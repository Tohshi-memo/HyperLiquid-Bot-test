# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T21:22:33.813152+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0141` n `13`; crypto_alt avg `0.2591` n `240`; crypto_major avg `0.1166` n `8`; equity avg `0.0263` n `188`; fx avg `0.0004` n `6`; index avg `0.0046` n `27`; metal avg `0.017` n `21`; unknown avg `0.6708` n `1290`
- 1h: commodity avg `0.0612` n `13`; crypto_alt avg `0.4238` n `240`; crypto_major avg `0.2304` n `8`; equity avg `0.1246` n `188`; fx avg `-0.0041` n `6`; index avg `0.0237` n `27`; metal avg `0.056` n `21`; unknown avg `96.1854` n `1122`
- 4h: commodity avg `0.1962` n `13`; crypto_alt avg `0.422` n `240`; crypto_major avg `-0.2915` n `8`; equity avg `0.3958` n `188`; fx avg `0.0008` n `6`; index avg `0.0978` n `27`; metal avg `0.0071` n `21`; unknown avg `5.9805` n `1100`
- 24h: commodity avg `0.3154` n `13`; crypto_alt avg `-3.0563` n `240`; crypto_major avg `-3.2947` n `8`; equity avg `0.2093` n `187`; fx avg `-0.1202` n `6`; index avg `0.0383` n `27`; metal avg `-0.2072` n `21`; unknown avg `0.5726` n `840`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1263`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0923`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0839`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0836`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0788`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0746`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0717`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0697`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0675`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0611`, n `668`, weak_sample_signal
