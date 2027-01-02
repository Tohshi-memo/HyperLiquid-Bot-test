# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T03:22:26.136627+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.01` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0599` n `13`; crypto_alt avg `-0.1846` n `240`; crypto_major avg `-0.1045` n `8`; equity avg `-0.1063` n `212`; fx avg `-0.0009` n `6`; index avg `-0.0116` n `27`; metal avg `-0.0045` n `21`; unknown avg `1.068` n `1505`
- 1h: commodity avg `-0.0682` n `13`; crypto_alt avg `-0.373` n `240`; crypto_major avg `-0.3362` n `8`; equity avg `-0.1192` n `212`; fx avg `-0.002` n `6`; index avg `-0.0031` n `27`; metal avg `-0.0424` n `21`; unknown avg `0.9584` n `1477`
- 4h: commodity avg `0.1875` n `13`; crypto_alt avg `-1.7287` n `240`; crypto_major avg `-0.9653` n `8`; equity avg `-0.1837` n `212`; fx avg `-0.0152` n `6`; index avg `-0.0367` n `27`; metal avg `-0.1698` n `21`; unknown avg `9.3609` n `1449`
- 24h: commodity avg `1.0547` n `13`; crypto_alt avg `-3.4535` n `240`; crypto_major avg `-3.1474` n `8`; equity avg `-1.1422` n `212`; fx avg `-0.053` n `6`; index avg `-0.1707` n `27`; metal avg `-0.2001` n `21`; unknown avg `1.5991` n `1121`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.1815`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1387`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1364`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1304`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1291`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1274`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1178`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1162`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1123`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.112`, n `668`, weak_sample_signal
