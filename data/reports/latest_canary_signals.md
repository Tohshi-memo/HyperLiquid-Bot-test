# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T18:37:34.526594+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0224` n `13`; crypto_alt avg `0.0858` n `240`; crypto_major avg `-0.0236` n `8`; equity avg `-0.0077` n `188`; fx avg `-0.0011` n `6`; index avg `0.0015` n `27`; metal avg `0.0117` n `21`; unknown avg `0.167` n `1290`
- 1h: commodity avg `0.03` n `13`; crypto_alt avg `0.2007` n `240`; crypto_major avg `-0.1784` n `8`; equity avg `0.0072` n `188`; fx avg `-0.0046` n `6`; index avg `0.0142` n `27`; metal avg `-0.0022` n `21`; unknown avg `-0.155` n `1268`
- 4h: commodity avg `0.0089` n `13`; crypto_alt avg `-0.4329` n `240`; crypto_major avg `-0.1589` n `8`; equity avg `-0.0313` n `187`; fx avg `-0.039` n `6`; index avg `-0.0305` n `27`; metal avg `-0.0351` n `21`; unknown avg `-0.6318` n `1258`
- 24h: commodity avg `0.1748` n `13`; crypto_alt avg `-3.447` n `240`; crypto_major avg `-3.1133` n `8`; equity avg `0.1535` n `187`; fx avg `-0.1267` n `6`; index avg `-0.0089` n `27`; metal avg `-0.2259` n `21`; unknown avg `-1.3697` n `858`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.13`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0951`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0882`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0857`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0794`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0761`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0682`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0682`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0662`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0588`, n `668`, weak_sample_signal
