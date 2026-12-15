# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T10:07:29.438783+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0376` n `13`; crypto_alt avg `-0.0372` n `240`; crypto_major avg `0.138` n `8`; equity avg `-0.0981` n `169`; fx avg `-0.0027` n `6`; index avg `-0.0125` n `27`; metal avg `0.0176` n `21`; unknown avg `0.1575` n `1264`
- 1h: commodity avg `-0.0441` n `13`; crypto_alt avg `0.2625` n `240`; crypto_major avg `0.1984` n `8`; equity avg `-0.2936` n `169`; fx avg `0.0068` n `6`; index avg `-0.0395` n `27`; metal avg `0.0378` n `21`; unknown avg `0.1084` n `1266`
- 4h: commodity avg `-0.3044` n `13`; crypto_alt avg `0.7084` n `240`; crypto_major avg `0.4609` n `8`; equity avg `-0.1462` n `169`; fx avg `0.0006` n `6`; index avg `-0.0228` n `27`; metal avg `0.0939` n `21`; unknown avg `311.3482` n `1190`
- 24h: commodity avg `-0.6132` n `13`; crypto_alt avg `-3.6896` n `240`; crypto_major avg `-3.7042` n `8`; equity avg `-1.6158` n `169`; fx avg `0.0603` n `6`; index avg `-0.2109` n `27`; metal avg `0.1058` n `21`; unknown avg `0.1132` n `1117`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1559`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1393`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1213`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1137`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1134`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1074`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1059`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1057`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1011`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.101`, n `668`, weak_sample_signal
