# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T12:37:33.168160+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0001` n `13`; crypto_alt avg `-0.1647` n `240`; crypto_major avg `-0.0077` n `8`; equity avg `-0.0016` n `170`; fx avg `0.0` n `6`; index avg `-0.0006` n `27`; metal avg `0.0014` n `21`; unknown avg `0.0147` n `1287`
- 1h: commodity avg `0.0214` n `13`; crypto_alt avg `-0.3156` n `240`; crypto_major avg `0.0375` n `8`; equity avg `-0.0485` n `170`; fx avg `0.0028` n `6`; index avg `-0.0053` n `27`; metal avg `-0.0012` n `21`; unknown avg `0.0469` n `1259`
- 4h: commodity avg `0.0199` n `13`; crypto_alt avg `-0.9042` n `240`; crypto_major avg `0.017` n `8`; equity avg `-0.2072` n `170`; fx avg `0.0028` n `6`; index avg `-0.0204` n `27`; metal avg `0.0038` n `21`; unknown avg `0.5502` n `1261`
- 24h: commodity avg `0.0671` n `13`; crypto_alt avg `-1.3705` n `240`; crypto_major avg `-0.4266` n `8`; equity avg `-0.5305` n `170`; fx avg `0.0003` n `6`; index avg `-0.0334` n `27`; metal avg `-0.0441` n `21`; unknown avg `-0.0763` n `982`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1196`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.09`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0857`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0811`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0766`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0739`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0664`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0652`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0616`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0568`, n `668`, weak_sample_signal
