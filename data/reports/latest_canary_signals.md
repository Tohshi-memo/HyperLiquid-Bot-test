# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T08:37:28.050650+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-1.558` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_index_leads_crypto: score `1.0914` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.1289` n `13`; crypto_alt avg `0.3977` n `240`; crypto_major avg `0.5446` n `8`; equity avg `0.1573` n `169`; fx avg `0.0022` n `6`; index avg `0.0159` n `27`; metal avg `0.0348` n `21`; unknown avg `1.3585` n `1280`
- 1h: commodity avg `-0.1314` n `13`; crypto_alt avg `0.0058` n `240`; crypto_major avg `-0.1188` n `8`; equity avg `-0.079` n `169`; fx avg `0.019` n `6`; index avg `-0.0214` n `27`; metal avg `-0.022` n `21`; unknown avg `0.1408` n `1224`
- 4h: commodity avg `-0.1702` n `13`; crypto_alt avg `-0.7369` n `240`; crypto_major avg `-0.9888` n `8`; equity avg `0.5692` n `169`; fx avg `0.0224` n `6`; index avg `0.1026` n `27`; metal avg `0.1427` n `21`; unknown avg `0.5667` n `1195`
- 24h: commodity avg `-0.4972` n `13`; crypto_alt avg `-4.536` n `240`; crypto_major avg `-4.5739` n `8`; equity avg `-1.3295` n `169`; fx avg `0.0695` n `6`; index avg `-0.1749` n `27`; metal avg `0.0745` n `21`; unknown avg `242.1375` n `1033`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1551`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1374`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1276`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1137`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1112`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.111`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1084`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1074`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1067`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0997`, n `668`, weak_sample_signal
