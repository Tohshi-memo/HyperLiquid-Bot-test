# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T04:52:24.196956+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0095` n `13`; crypto_alt avg `-0.1825` n `240`; crypto_major avg `-0.045` n `8`; equity avg `0.0166` n `169`; fx avg `0.0056` n `6`; index avg `-0.0018` n `27`; metal avg `-0.0122` n `21`; unknown avg `-0.046` n `1278`
- 1h: commodity avg `-0.0261` n `13`; crypto_alt avg `-0.2601` n `240`; crypto_major avg `0.0766` n `8`; equity avg `0.1036` n `169`; fx avg `-0.0396` n `6`; index avg `-0.0151` n `27`; metal avg `-0.0255` n `21`; unknown avg `0.3282` n `1250`
- 4h: commodity avg `0.1248` n `13`; crypto_alt avg `1.2331` n `240`; crypto_major avg `1.3391` n `8`; equity avg `2.0619` n `169`; fx avg `-0.058` n `6`; index avg `0.2436` n `27`; metal avg `-0.0338` n `21`; unknown avg `2.0897` n `1246`
- 24h: commodity avg `-0.1373` n `13`; crypto_alt avg `1.246` n `240`; crypto_major avg `1.3585` n `8`; equity avg `0.9012` n `169`; fx avg `0.1135` n `6`; index avg `0.0428` n `27`; metal avg `0.0146` n `21`; unknown avg `45.2263` n `1125`

## Correlations

- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1617`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.156`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1541`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1468`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1237`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1217`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1196`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1195`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1133`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0986`, n `668`, weak_sample_signal
