# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T13:07:29.247723+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.1035` n `13`; crypto_alt avg `0.0528` n `240`; crypto_major avg `-0.0309` n `8`; equity avg `0.0135` n `170`; fx avg `0.0216` n `6`; index avg `0.0058` n `27`; metal avg `0.1329` n `21`; unknown avg `-0.0992` n `1260`
- 1h: commodity avg `-0.0019` n `13`; crypto_alt avg `-0.0207` n `240`; crypto_major avg `0.0113` n `8`; equity avg `0.2392` n `170`; fx avg `-0.0351` n `6`; index avg `0.0089` n `27`; metal avg `0.2612` n `21`; unknown avg `-0.3003` n `1262`
- 4h: commodity avg `0.0573` n `13`; crypto_alt avg `0.5781` n `240`; crypto_major avg `1.222` n `8`; equity avg `0.8012` n `170`; fx avg `-0.082` n `6`; index avg `0.0605` n `27`; metal avg `0.2978` n `21`; unknown avg `0.0733` n `1248`
- 24h: commodity avg `0.743` n `13`; crypto_alt avg `3.1929` n `240`; crypto_major avg `3.5013` n `8`; equity avg `4.0963` n `170`; fx avg `-0.1249` n `6`; index avg `0.3617` n `27`; metal avg `0.906` n `21`; unknown avg `2.5021` n `1100`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1748`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.145`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1266`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0993`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0952`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0852`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0782`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0742`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0728`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0689`, n `668`, weak_sample_signal
