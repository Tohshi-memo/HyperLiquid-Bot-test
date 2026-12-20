# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T15:37:30.408893+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0077` n `13`; crypto_alt avg `0.0542` n `240`; crypto_major avg `0.0793` n `8`; equity avg `0.0395` n `170`; fx avg `0.001` n `6`; index avg `0.0028` n `27`; metal avg `-0.0005` n `21`; unknown avg `-0.0015` n `1287`
- 1h: commodity avg `-0.0006` n `13`; crypto_alt avg `-0.5103` n `240`; crypto_major avg `-0.2417` n `8`; equity avg `-0.0395` n `170`; fx avg `0.0072` n `6`; index avg `-0.0048` n `27`; metal avg `-0.0121` n `21`; unknown avg `0.4967` n `1269`
- 4h: commodity avg `0.0375` n `13`; crypto_alt avg `-0.3329` n `240`; crypto_major avg `-0.5918` n `8`; equity avg `-0.1644` n `170`; fx avg `0.0176` n `6`; index avg `-0.0125` n `27`; metal avg `-0.0074` n `21`; unknown avg `0.6621` n `1259`
- 24h: commodity avg `0.0472` n `13`; crypto_alt avg `-1.5056` n `240`; crypto_major avg `-1.4757` n `8`; equity avg `-0.7096` n `170`; fx avg `0.0061` n `6`; index avg `-0.0473` n `27`; metal avg `-0.0419` n `21`; unknown avg `0.6186` n `990`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1152`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0895`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0869`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0808`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0792`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0763`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0683`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0662`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0661`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0615`, n `668`, weak_sample_signal
