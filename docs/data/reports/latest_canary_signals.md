# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T12:22:26.816376+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0082` n `13`; crypto_alt avg `-0.0319` n `240`; crypto_major avg `-0.0642` n `8`; equity avg `0.0016` n `170`; fx avg `0.001` n `6`; index avg `-0.0027` n `27`; metal avg `-0.0029` n `21`; unknown avg `0.0737` n `1289`
- 1h: commodity avg `0.0304` n `13`; crypto_alt avg `-0.1888` n `240`; crypto_major avg `0.0671` n `8`; equity avg `-0.0342` n `170`; fx avg `0.0026` n `6`; index avg `-0.0018` n `27`; metal avg `-0.0034` n `21`; unknown avg `-0.0456` n `1257`
- 4h: commodity avg `0.0115` n `13`; crypto_alt avg `-0.6116` n `240`; crypto_major avg `0.2433` n `8`; equity avg `-0.242` n `170`; fx avg `0.0028` n `6`; index avg `-0.0237` n `27`; metal avg `0.0047` n `21`; unknown avg `0.3838` n `1261`
- 24h: commodity avg `0.0736` n `13`; crypto_alt avg `-1.2084` n `240`; crypto_major avg `-0.5176` n `8`; equity avg `-0.5445` n `170`; fx avg `0.0003` n `6`; index avg `-0.0337` n `27`; metal avg `-0.0487` n `21`; unknown avg `-0.3468` n `984`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1193`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0885`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0852`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0809`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0765`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0736`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0663`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.065`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0616`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0567`, n `668`, weak_sample_signal
