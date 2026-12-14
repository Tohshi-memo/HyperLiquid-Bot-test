# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T05:52:28.418887+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0695` n `13`; crypto_alt avg `-0.0322` n `240`; crypto_major avg `0.0801` n `8`; equity avg `0.0153` n `169`; fx avg `-0.0054` n `6`; index avg `-0.0094` n `27`; metal avg `-0.0243` n `21`; unknown avg `2.6168` n `1275`
- 1h: commodity avg `0.0745` n `13`; crypto_alt avg `-0.095` n `240`; crypto_major avg `-0.0732` n `8`; equity avg `-0.331` n `169`; fx avg `-0.0254` n `6`; index avg `-0.0367` n `27`; metal avg `-0.0108` n `21`; unknown avg `0.327` n `1259`
- 4h: commodity avg `0.1948` n `13`; crypto_alt avg `0.5406` n `240`; crypto_major avg `0.2424` n `8`; equity avg `-0.4074` n `169`; fx avg `0.0592` n `6`; index avg `-0.0507` n `27`; metal avg `-0.1154` n `21`; unknown avg `2.3896` n `1243`
- 24h: commodity avg `0.3118` n `13`; crypto_alt avg `-0.4582` n `240`; crypto_major avg `-1.1848` n `8`; equity avg `-1.1964` n `169`; fx avg `-0.0267` n `6`; index avg `-0.0655` n `27`; metal avg `-0.3598` n `21`; unknown avg `194.8662` n `1032`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1583`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1326`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1134`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1123`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1114`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1052`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1042`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.091`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0888`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.086`, n `668`, weak_sample_signal
