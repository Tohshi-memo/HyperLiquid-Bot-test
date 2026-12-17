# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T16:07:28.208839+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0098` n `13`; crypto_alt avg `0.1593` n `240`; crypto_major avg `0.123` n `8`; equity avg `0.0892` n `170`; fx avg `0.0117` n `6`; index avg `0.0065` n `27`; metal avg `-0.0239` n `21`; unknown avg `0.0521` n `1246`
- 1h: commodity avg `0.009` n `13`; crypto_alt avg `-0.2116` n `240`; crypto_major avg `-0.4426` n `8`; equity avg `0.211` n `170`; fx avg `0.0445` n `6`; index avg `0.0294` n `27`; metal avg `0.0484` n `21`; unknown avg `-0.3495` n `1246`
- 4h: commodity avg `-0.2591` n `13`; crypto_alt avg `0.661` n `240`; crypto_major avg `0.5047` n `8`; equity avg `1.6332` n `170`; fx avg `-0.0509` n `6`; index avg `0.1633` n `27`; metal avg `0.0622` n `21`; unknown avg `-0.588` n `1248`
- 24h: commodity avg `0.4327` n `13`; crypto_alt avg `5.6799` n `240`; crypto_major avg `6.5142` n `8`; equity avg `7.0168` n `170`; fx avg `-0.1689` n `6`; index avg `0.6491` n `27`; metal avg `0.8881` n `21`; unknown avg `8.0904` n `1098`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.161`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1418`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.141`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1289`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1237`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0863`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0788`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0667`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.057`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.053`, n `668`, weak_sample_signal
