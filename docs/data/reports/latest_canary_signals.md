# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T20:22:36.729021+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0017` n `13`; crypto_alt avg `-0.0733` n `240`; crypto_major avg `0.0338` n `8`; equity avg `0.0911` n `170`; fx avg `-0.0158` n `6`; index avg `-0.0098` n `27`; metal avg `0.0013` n `21`; unknown avg `-0.1441` n `1249`
- 1h: commodity avg `0.0427` n `13`; crypto_alt avg `-0.0876` n `240`; crypto_major avg `-0.1041` n `8`; equity avg `0.1026` n `170`; fx avg `-0.0125` n `6`; index avg `0.0061` n `27`; metal avg `0.0268` n `21`; unknown avg `-0.1933` n `1249`
- 4h: commodity avg `-0.0222` n `13`; crypto_alt avg `0.8714` n `240`; crypto_major avg `0.8138` n `8`; equity avg `0.7608` n `170`; fx avg `0.0065` n `6`; index avg `0.0451` n `27`; metal avg `0.0652` n `21`; unknown avg `-0.2129` n `1247`
- 24h: commodity avg `-0.0349` n `13`; crypto_alt avg `0.0644` n `240`; crypto_major avg `-0.4826` n `8`; equity avg `0.5192` n `170`; fx avg `-0.0496` n `6`; index avg `0.0498` n `27`; metal avg `-0.3082` n `21`; unknown avg `-1.7509` n `1109`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1197`, n `669`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1181`, n `669`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0851`, n `669`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.084`, n `669`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0806`, n `669`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0805`, n `669`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0792`, n `669`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0774`, n `669`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0738`, n `669`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0731`, n `669`, weak_sample_signal
