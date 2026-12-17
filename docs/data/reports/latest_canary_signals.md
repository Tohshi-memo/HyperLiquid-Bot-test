# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T21:37:53.479896+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0251` n `13`; crypto_alt avg `-0.0546` n `240`; crypto_major avg `-0.0809` n `8`; equity avg `-0.1112` n `170`; fx avg `-0.0044` n `6`; index avg `-0.0181` n `27`; metal avg `-0.0569` n `21`; unknown avg `-0.2166` n `1271`
- 1h: commodity avg `-0.0011` n `13`; crypto_alt avg `-0.2274` n `240`; crypto_major avg `-0.5034` n `8`; equity avg `-0.8408` n `170`; fx avg `-0.0074` n `6`; index avg `-0.0759` n `27`; metal avg `-0.1392` n `21`; unknown avg `5.0178` n `1233`
- 4h: commodity avg `0.1128` n `13`; crypto_alt avg `-0.1684` n `240`; crypto_major avg `-0.7715` n `8`; equity avg `-0.399` n `170`; fx avg `0.0187` n `6`; index avg `-0.0257` n `27`; metal avg `-0.0481` n `21`; unknown avg `263.3148` n `1216`
- 24h: commodity avg `0.2822` n `13`; crypto_alt avg `5.909` n `240`; crypto_major avg `5.4035` n `8`; equity avg `4.1426` n `170`; fx avg `-0.1337` n `6`; index avg `0.4094` n `27`; metal avg `0.6527` n `21`; unknown avg `288.3551` n `1110`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1866`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1817`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1784`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1627`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1569`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1177`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0926`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0892`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0811`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0791`, n `668`, weak_sample_signal
