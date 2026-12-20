# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T16:37:30.878400+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0152` n `13`; crypto_alt avg `0.1936` n `240`; crypto_major avg `0.1834` n `8`; equity avg `0.0342` n `170`; fx avg `-0.0023` n `6`; index avg `0.0026` n `27`; metal avg `0.0032` n `21`; unknown avg `0.2856` n `1285`
- 1h: commodity avg `-0.0024` n `13`; crypto_alt avg `0.0486` n `240`; crypto_major avg `0.3119` n `8`; equity avg `0.1274` n `170`; fx avg `0.0009` n `6`; index avg `0.0166` n `27`; metal avg `0.0109` n `21`; unknown avg `2.1213` n `1257`
- 4h: commodity avg `0.0137` n `13`; crypto_alt avg `0.0326` n `240`; crypto_major avg `-0.3195` n `8`; equity avg `0.0112` n `170`; fx avg `0.0156` n `6`; index avg `0.0094` n `27`; metal avg `0.0048` n `21`; unknown avg `174.6323` n `1259`
- 24h: commodity avg `0.0418` n `13`; crypto_alt avg `-1.4804` n `240`; crypto_major avg `-0.9622` n `8`; equity avg `-0.5387` n `170`; fx avg `-0.0005` n `6`; index avg `-0.0293` n `27`; metal avg `-0.0257` n `21`; unknown avg `2.8421` n `1000`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1146`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0914`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0879`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.081`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0749`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0746`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.067`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0661`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0644`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0613`, n `668`, weak_sample_signal
