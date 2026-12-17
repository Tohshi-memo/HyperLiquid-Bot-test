# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T18:52:55.322043+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0367` n `13`; crypto_alt avg `0.0074` n `240`; crypto_major avg `-0.0015` n `8`; equity avg `0.0815` n `170`; fx avg `-0.005` n `6`; index avg `0.009` n `27`; metal avg `0.0153` n `21`; unknown avg `-0.0783` n `1279`
- 1h: commodity avg `-0.083` n `13`; crypto_alt avg `-0.0023` n `240`; crypto_major avg `-0.3365` n `8`; equity avg `0.2162` n `170`; fx avg `-0.01` n `6`; index avg `0.0256` n `27`; metal avg `-0.022` n `21`; unknown avg `-0.4228` n `1256`
- 4h: commodity avg `-0.0002` n `13`; crypto_alt avg `1.8824` n `240`; crypto_major avg `1.5506` n `8`; equity avg `1.2969` n `170`; fx avg `0.0423` n `6`; index avg `0.2033` n `27`; metal avg `0.1436` n `21`; unknown avg `63.5679` n `1244`
- 24h: commodity avg `0.2408` n `13`; crypto_alt avg `6.2482` n `240`; crypto_major avg `6.2969` n `8`; equity avg `5.7922` n `170`; fx avg `-0.1453` n `6`; index avg `0.5375` n `27`; metal avg `0.9342` n `21`; unknown avg `76.6763` n `1098`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1964`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.188`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1798`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1636`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.161`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1576`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0916`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0748`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0639`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0573`, n `668`, weak_sample_signal
