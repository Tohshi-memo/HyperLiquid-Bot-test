# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T08:22:53.837754+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0002` n `13`; crypto_alt avg `-0.0588` n `240`; crypto_major avg `-0.1324` n `8`; equity avg `-0.0358` n `170`; fx avg `0.0001` n `6`; index avg `0.0037` n `27`; metal avg `-0.0039` n `21`; unknown avg `-0.0328` n `1286`
- 1h: commodity avg `0.0313` n `13`; crypto_alt avg `0.0326` n `240`; crypto_major avg `0.1673` n `8`; equity avg `-0.001` n `170`; fx avg `0.0061` n `6`; index avg `0.0085` n `27`; metal avg `0.0017` n `21`; unknown avg `0.1878` n `1232`
- 4h: commodity avg `0.0049` n `13`; crypto_alt avg `0.1854` n `240`; crypto_major avg `0.2138` n `8`; equity avg `0.0243` n `170`; fx avg `0.006` n `6`; index avg `0.0171` n `27`; metal avg `0.011` n `21`; unknown avg `0.0751` n `1198`
- 24h: commodity avg `0.0285` n `13`; crypto_alt avg `-0.9203` n `240`; crypto_major avg `-1.123` n `8`; equity avg `-0.4128` n `170`; fx avg `-0.0105` n `6`; index avg `-0.0255` n `27`; metal avg `-0.0526` n `21`; unknown avg `5.0832` n `920`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1189`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0858`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0805`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0796`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0741`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0664`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0631`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0615`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0591`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.057`, n `668`, weak_sample_signal
