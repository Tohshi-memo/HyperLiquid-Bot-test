# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T11:22:25.760173+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `72.23` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `-0.0023` n `13`; crypto_alt avg `0.1754` n `240`; crypto_major avg `0.1071` n `8`; equity avg `-0.0399` n `169`; fx avg `0.0015` n `6`; index avg `-0.003` n `27`; metal avg `0.0043` n `21`; unknown avg `0.1348` n `1272`
- 1h: commodity avg `-0.0178` n `13`; crypto_alt avg `0.1023` n `240`; crypto_major avg `-0.215` n `8`; equity avg `-0.1184` n `169`; fx avg `0.0002` n `6`; index avg `-0.0153` n `27`; metal avg `0.0007` n `21`; unknown avg `0.1671` n `1260`
- 4h: commodity avg `-0.0062` n `13`; crypto_alt avg `-0.4057` n `240`; crypto_major avg `-1.0075` n `8`; equity avg `-0.2793` n `169`; fx avg `-0.0025` n `6`; index avg `-0.0196` n `27`; metal avg `0.0026` n `21`; unknown avg `1.564` n `1226`
- 24h: commodity avg `0.0768` n `13`; crypto_alt avg `0.8038` n `240`; crypto_major avg `0.3911` n `8`; equity avg `0.2687` n `169`; fx avg `0.0164` n `6`; index avg `0.0158` n `27`; metal avg `0.0403` n `21`; unknown avg `113.7074` n `1087`

## Correlations

- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1526`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.151`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1193`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1167`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1085`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1049`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0959`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0928`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0925`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0872`, n `668`, weak_sample_signal
