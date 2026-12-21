# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T01:55:14.926688+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0282` n `13`; crypto_alt avg `0.059` n `240`; crypto_major avg `0.1241` n `8`; equity avg `0.2785` n `170`; fx avg `-0.001` n `6`; index avg `0.0106` n `27`; metal avg `-0.0416` n `21`; unknown avg `28.9536` n `1285`
- 1h: commodity avg `0.1114` n `13`; crypto_alt avg `-0.1539` n `240`; crypto_major avg `-0.0328` n `8`; equity avg `0.0654` n `170`; fx avg `0.0277` n `6`; index avg `-0.0168` n `27`; metal avg `-0.0386` n `21`; unknown avg `0.1941` n `1259`
- 4h: commodity avg `0.0089` n `13`; crypto_alt avg `-0.871` n `240`; crypto_major avg `-0.7313` n `8`; equity avg `-0.1387` n `170`; fx avg `-0.0469` n `6`; index avg `-0.0347` n `27`; metal avg `0.2663` n `21`; unknown avg `0.1593` n `1209`
- 24h: commodity avg `0.0048` n `13`; crypto_alt avg `-2.6185` n `240`; crypto_major avg `-1.6897` n `8`; equity avg `-0.551` n `170`; fx avg `-0.0608` n `6`; index avg `-0.0572` n `27`; metal avg `0.2539` n `21`; unknown avg `1.0809` n `990`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1144`, n `669`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0857`, n `669`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0842`, n `669`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0787`, n `669`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0765`, n `669`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0756`, n `669`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0751`, n `669`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0741`, n `669`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0678`, n `669`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0678`, n `669`, weak_sample_signal
