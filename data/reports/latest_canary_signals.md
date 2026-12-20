# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T12:52:31.031124+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0019` n `13`; crypto_alt avg `0.0702` n `240`; crypto_major avg `-0.0003` n `8`; equity avg `0.0048` n `170`; fx avg `-0.0013` n `6`; index avg `0.0048` n `27`; metal avg `-0.0015` n `21`; unknown avg `0.25` n `1289`
- 1h: commodity avg `0.0153` n `13`; crypto_alt avg `-0.1585` n `240`; crypto_major avg `0.0093` n `8`; equity avg `-0.0361` n `170`; fx avg `-0.0007` n `6`; index avg `-0.0013` n `27`; metal avg `-0.0043` n `21`; unknown avg `0.2155` n `1263`
- 4h: commodity avg `0.012` n `13`; crypto_alt avg `-0.6693` n `240`; crypto_major avg `0.1098` n `8`; equity avg `-0.1753` n `170`; fx avg `0.0009` n `6`; index avg `-0.012` n `27`; metal avg `0.0033` n `21`; unknown avg `0.5459` n `1259`
- 24h: commodity avg `0.0679` n `13`; crypto_alt avg `-1.3969` n `240`; crypto_major avg `-0.4567` n `8`; equity avg `-0.5298` n `170`; fx avg `0.0005` n `6`; index avg `-0.0366` n `27`; metal avg `-0.0449` n `21`; unknown avg `-0.1593` n `986`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.12`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0907`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0859`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0812`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0768`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0742`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0665`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0653`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0617`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0569`, n `668`, weak_sample_signal
