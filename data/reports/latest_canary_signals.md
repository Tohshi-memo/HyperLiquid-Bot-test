# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T06:52:32.814327+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0066` n `13`; crypto_alt avg `-0.029` n `240`; crypto_major avg `0.0882` n `8`; equity avg `0.0246` n `169`; fx avg `0.0` n `6`; index avg `0.0013` n `27`; metal avg `-0.0062` n `21`; unknown avg `0.0357` n `1277`
- 1h: commodity avg `-0.0695` n `13`; crypto_alt avg `-0.1334` n `240`; crypto_major avg `0.1414` n `8`; equity avg `0.1564` n `169`; fx avg `-0.0006` n `6`; index avg `0.0072` n `27`; metal avg `0.0023` n `21`; unknown avg `-0.1001` n `1237`
- 4h: commodity avg `-0.1159` n `13`; crypto_alt avg `-0.0848` n `240`; crypto_major avg `0.5846` n `8`; equity avg `0.1271` n `169`; fx avg `0.0172` n `6`; index avg `-0.0054` n `27`; metal avg `0.0163` n `21`; unknown avg `-0.1703` n `1223`
- 24h: commodity avg `-0.9484` n `13`; crypto_alt avg `0.832` n `240`; crypto_major avg `0.8857` n `8`; equity avg `1.92` n `169`; fx avg `-0.0357` n `6`; index avg `0.2838` n `27`; metal avg `0.4803` n `21`; unknown avg `6.8477` n `952`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1698`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1151`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1084`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1076`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1056`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1041`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0944`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0932`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0919`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0918`, n `668`, weak_sample_signal
