# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T14:07:26.416392+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0115` n `13`; crypto_alt avg `-0.7503` n `240`; crypto_major avg `-1.3744` n `8`; equity avg `-0.2282` n `170`; fx avg `-0.0005` n `6`; index avg `-0.0124` n `27`; metal avg `-0.0226` n `21`; unknown avg `1.6375` n `1271`
- 1h: commodity avg `0.0174` n `13`; crypto_alt avg `0.7017` n `240`; crypto_major avg `-0.1528` n `8`; equity avg `0.0464` n `170`; fx avg `0.0017` n `6`; index avg `0.0021` n `27`; metal avg `0.0153` n `21`; unknown avg `0.9248` n `1273`
- 4h: commodity avg `0.0371` n `13`; crypto_alt avg `0.3002` n `240`; crypto_major avg `0.0946` n `8`; equity avg `0.0542` n `170`; fx avg `0.0168` n `6`; index avg `-0.0` n `27`; metal avg `0.0145` n `21`; unknown avg `0.6364` n `1259`
- 24h: commodity avg `0.0452` n `13`; crypto_alt avg `-0.5927` n `240`; crypto_major avg `-0.5824` n `8`; equity avg `-0.5205` n `170`; fx avg `0.0016` n `6`; index avg `-0.0397` n `27`; metal avg `-0.0158` n `21`; unknown avg `-0.0094` n `986`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1136`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0862`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0813`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0735`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0692`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.066`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0632`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0624`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0562`, n `668`, weak_sample_signal
