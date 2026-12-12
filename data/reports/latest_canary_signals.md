# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T03:37:31.498379+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0081` n `13`; crypto_alt avg `0.2099` n `240`; crypto_major avg `0.1841` n `8`; equity avg `0.0504` n `169`; fx avg `0.0013` n `6`; index avg `-0.0014` n `27`; metal avg `0.0093` n `21`; unknown avg `1.8971` n `1275`
- 1h: commodity avg `-0.0524` n `13`; crypto_alt avg `0.1792` n `240`; crypto_major avg `0.1775` n `8`; equity avg `-0.0113` n `169`; fx avg `0.0177` n `6`; index avg `-0.0092` n `27`; metal avg `0.0092` n `21`; unknown avg `0.2543` n `1259`
- 4h: commodity avg `-0.077` n `13`; crypto_alt avg `0.0153` n `240`; crypto_major avg `0.5765` n `8`; equity avg `0.1487` n `169`; fx avg `0.0304` n `6`; index avg `-0.0032` n `27`; metal avg `0.0284` n `21`; unknown avg `2.0294` n `1247`
- 24h: commodity avg `-1.1469` n `13`; crypto_alt avg `1.1464` n `240`; crypto_major avg `0.4779` n `8`; equity avg `1.8265` n `169`; fx avg `-0.0886` n `6`; index avg `0.2004` n `27`; metal avg `0.6502` n `21`; unknown avg `215.886` n `954`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1725`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1155`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1125`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1092`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1087`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0967`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0938`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0935`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0929`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.091`, n `668`, weak_sample_signal
