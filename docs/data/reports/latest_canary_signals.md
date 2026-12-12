# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T18:37:29.892105+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0018` n `13`; crypto_alt avg `-0.0991` n `240`; crypto_major avg `-0.0882` n `8`; equity avg `0.0538` n `169`; fx avg `-0.001` n `6`; index avg `0.0049` n `27`; metal avg `0.0076` n `21`; unknown avg `0.0154` n `1278`
- 1h: commodity avg `0.0151` n `13`; crypto_alt avg `-0.3154` n `240`; crypto_major avg `-0.3975` n `8`; equity avg `0.0306` n `169`; fx avg `0.0084` n `6`; index avg `-0.0034` n `27`; metal avg `0.0085` n `21`; unknown avg `-0.0546` n `1242`
- 4h: commodity avg `0.0124` n `13`; crypto_alt avg `-0.0685` n `240`; crypto_major avg `-0.9339` n `8`; equity avg `-0.0939` n `169`; fx avg `0.0005` n `6`; index avg `-0.0182` n `27`; metal avg `0.0015` n `21`; unknown avg `0.2822` n `1215`
- 24h: commodity avg `-0.2782` n `13`; crypto_alt avg `-0.5595` n `240`; crypto_major avg `0.9439` n `8`; equity avg `0.0559` n `169`; fx avg `-0.0133` n `6`; index avg `-0.058` n `27`; metal avg `0.0442` n `21`; unknown avg `0.3204` n `1077`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1632`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1271`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1166`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1116`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1084`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0981`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0941`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0912`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0882`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0848`, n `668`, weak_sample_signal
