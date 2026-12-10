# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T04:22:25.105476+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0072` n `13`; crypto_alt avg `0.2749` n `240`; crypto_major avg `0.1744` n `8`; equity avg `0.0364` n `169`; fx avg `-0.0081` n `6`; index avg `-0.0082` n `27`; metal avg `0.0494` n `21`; unknown avg `0.4097` n `1264`
- 1h: commodity avg `0.014` n `13`; crypto_alt avg `0.2784` n `240`; crypto_major avg `0.0073` n `8`; equity avg `0.1527` n `169`; fx avg `-0.0018` n `6`; index avg `0.0099` n `27`; metal avg `0.0434` n `21`; unknown avg `0.1337` n `1252`
- 4h: commodity avg `-0.1709` n `13`; crypto_alt avg `0.0155` n `240`; crypto_major avg `-0.9345` n `8`; equity avg `-1.4674` n `169`; fx avg `-0.0078` n `6`; index avg `-0.0963` n `27`; metal avg `-0.2664` n `21`; unknown avg `3.6069` n `1246`
- 24h: commodity avg `-0.2963` n `13`; crypto_alt avg `1.6872` n `240`; crypto_major avg `2.8822` n `8`; equity avg `2.7543` n `169`; fx avg `0.0545` n `6`; index avg `0.1587` n `27`; metal avg `0.0744` n `21`; unknown avg `152.3895` n `1006`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1333`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1213`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1072`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0945`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0922`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0897`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.088`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0832`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0769`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0615`, n `668`, weak_sample_signal
