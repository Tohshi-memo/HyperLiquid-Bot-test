# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T17:52:59.208008+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0404` n `13`; crypto_alt avg `0.0928` n `240`; crypto_major avg `0.1744` n `8`; equity avg `-0.2118` n `169`; fx avg `-0.007` n `6`; index avg `-0.0249` n `27`; metal avg `-0.0196` n `21`; unknown avg `-0.3867` n `1272`
- 1h: commodity avg `0.0727` n `13`; crypto_alt avg `0.0259` n `240`; crypto_major avg `-0.1045` n `8`; equity avg `-0.4357` n `169`; fx avg `-0.0225` n `6`; index avg `-0.0404` n `27`; metal avg `-0.0721` n `21`; unknown avg `-0.3363` n `1258`
- 4h: commodity avg `0.0718` n `13`; crypto_alt avg `-0.8345` n `240`; crypto_major avg `-0.9046` n `8`; equity avg `-1.5703` n `169`; fx avg `-0.0252` n `6`; index avg `-0.2094` n `27`; metal avg `-0.4919` n `21`; unknown avg `342.7207` n `1244`
- 24h: commodity avg `0.118` n `13`; crypto_alt avg `-0.3084` n `240`; crypto_major avg `-2.6795` n `8`; equity avg `-1.9319` n `169`; fx avg `-0.0863` n `6`; index avg `-0.2968` n `27`; metal avg `-0.6569` n `21`; unknown avg `76.4778` n `1070`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1642`, n `669`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1373`, n `669`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.124`, n `669`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0923`, n `669`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0829`, n `669`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.072`, n `669`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0633`, n `669`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0631`, n `669`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.063`, n `669`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0546`, n `669`, weak_sample_signal
