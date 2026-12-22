# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T13:37:33.346120+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0137` n `13`; crypto_alt avg `0.1334` n `240`; crypto_major avg `0.0771` n `8`; equity avg `0.2179` n `188`; fx avg `-0.003` n `6`; index avg `0.0329` n `27`; metal avg `0.0306` n `21`; unknown avg `0.475` n `1360`
- 1h: commodity avg `0.3318` n `13`; crypto_alt avg `-0.3115` n `240`; crypto_major avg `-0.481` n `8`; equity avg `-0.3201` n `188`; fx avg `0.0131` n `6`; index avg `-0.0156` n `27`; metal avg `-0.0275` n `21`; unknown avg `0.6371` n `1342`
- 4h: commodity avg `0.3668` n `13`; crypto_alt avg `-0.8854` n `240`; crypto_major avg `-0.3501` n `8`; equity avg `-0.5936` n `188`; fx avg `0.0227` n `6`; index avg `-0.0605` n `27`; metal avg `-0.1421` n `21`; unknown avg `-0.2087` n `1226`
- 24h: commodity avg `0.989` n `13`; crypto_alt avg `-1.315` n `240`; crypto_major avg `-0.5333` n `8`; equity avg `-2.9735` n `187`; fx avg `0.0773` n `6`; index avg `-0.3219` n `27`; metal avg `-0.4622` n `21`; unknown avg `0.766` n `994`

## Correlations

- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1088`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1001`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0931`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.079`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0731`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0696`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.069`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0648`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0598`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0591`, n `668`, weak_sample_signal
