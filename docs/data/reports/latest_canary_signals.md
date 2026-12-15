# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T14:22:27.487700+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0565` n `13`; crypto_alt avg `0.0186` n `240`; crypto_major avg `-0.2801` n `8`; equity avg `0.1074` n `169`; fx avg `-0.0017` n `6`; index avg `0.0228` n `27`; metal avg `0.0652` n `21`; unknown avg `0.443` n `1282`
- 1h: commodity avg `0.003` n `13`; crypto_alt avg `-0.1636` n `240`; crypto_major avg `-0.5839` n `8`; equity avg `-0.2705` n `169`; fx avg `0.0126` n `6`; index avg `-0.0193` n `27`; metal avg `-0.1354` n `21`; unknown avg `0.8064` n `1264`
- 4h: commodity avg `0.1571` n `13`; crypto_alt avg `0.4875` n `240`; crypto_major avg `1.0002` n `8`; equity avg `0.3193` n `169`; fx avg `0.0144` n `6`; index avg `0.0552` n `27`; metal avg `-0.1477` n `21`; unknown avg `0.6738` n `1252`
- 24h: commodity avg `-0.2174` n `13`; crypto_alt avg `-2.9146` n `240`; crypto_major avg `-2.7171` n `8`; equity avg `-0.9179` n `169`; fx avg `0.139` n `6`; index avg `-0.1562` n `27`; metal avg `-0.2335` n `21`; unknown avg `0.3736` n `1115`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.158`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1416`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1172`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1131`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1125`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1069`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1064`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0981`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0962`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0938`, n `668`, weak_sample_signal
