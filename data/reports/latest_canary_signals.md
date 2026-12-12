# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T22:22:35.575033+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0483` n `13`; crypto_alt avg `-0.0403` n `240`; crypto_major avg `0.1075` n `8`; equity avg `0.025` n `169`; fx avg `0.0` n `6`; index avg `0.0015` n `27`; metal avg `0.0052` n `21`; unknown avg `0.1446` n `1276`
- 1h: commodity avg `0.004` n `13`; crypto_alt avg `0.0357` n `240`; crypto_major avg `0.2945` n `8`; equity avg `0.06` n `169`; fx avg `-0.0008` n `6`; index avg `0.0078` n `27`; metal avg `0.0103` n `21`; unknown avg `0.1281` n `1256`
- 4h: commodity avg `-0.0041` n `13`; crypto_alt avg `0.0619` n `240`; crypto_major avg `0.4494` n `8`; equity avg `0.0602` n `169`; fx avg `0.0088` n `6`; index avg `0.0074` n `27`; metal avg `0.0179` n `21`; unknown avg `4.2727` n `1182`
- 24h: commodity avg `-0.0421` n `13`; crypto_alt avg `0.0942` n `240`; crypto_major avg `1.3572` n `8`; equity avg `0.4393` n `169`; fx avg `-0.0002` n `6`; index avg `0.0007` n `27`; metal avg `0.0245` n `21`; unknown avg `1.5595` n `1105`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1593`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1226`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.111`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1083`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.102`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1013`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0954`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0861`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0774`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0766`, n `668`, weak_sample_signal
