# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T05:22:22.255583+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0238` n `13`; crypto_alt avg `-0.2904` n `239`; crypto_major avg `-0.387` n `8`; equity avg `-0.1726` n `168`; fx avg `-0.0061` n `6`; index avg `-0.0052` n `27`; metal avg `-0.1402` n `21`; unknown avg `0.4554` n `1261`
- 1h: commodity avg `0.0625` n `13`; crypto_alt avg `0.1436` n `239`; crypto_major avg `0.1586` n `8`; equity avg `0.0098` n `168`; fx avg `0.0159` n `6`; index avg `0.0101` n `27`; metal avg `-0.0803` n `21`; unknown avg `58.0263` n `1263`
- 4h: commodity avg `0.4073` n `13`; crypto_alt avg `0.001` n `239`; crypto_major avg `0.5681` n `8`; equity avg `0.2582` n `168`; fx avg `-0.1202` n `6`; index avg `0.0711` n `27`; metal avg `-0.1679` n `21`; unknown avg `6.2441` n `1241`
- 24h: commodity avg `0.1719` n `13`; crypto_alt avg `0.6715` n `239`; crypto_major avg `2.1374` n `8`; equity avg `2.0331` n `168`; fx avg `-0.0935` n `6`; index avg `0.279` n `27`; metal avg `0.0059` n `20`; unknown avg `182.3967` n `968`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1451`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1346`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1156`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1103`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0831`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0802`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0766`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0706`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0683`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0653`, n `668`, weak_sample_signal
