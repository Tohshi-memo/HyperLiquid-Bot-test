# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T12:22:27.734541+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0179` n `13`; crypto_alt avg `0.1305` n `240`; crypto_major avg `0.2524` n `8`; equity avg `0.1077` n `170`; fx avg `0.0122` n `6`; index avg `0.0044` n `27`; metal avg `0.0164` n `21`; unknown avg `-0.0231` n `1279`
- 1h: commodity avg `-0.021` n `13`; crypto_alt avg `0.1519` n `240`; crypto_major avg `0.106` n `8`; equity avg `0.443` n `170`; fx avg `0.0089` n `6`; index avg `0.0441` n `27`; metal avg `0.0426` n `21`; unknown avg `0.1158` n `1251`
- 4h: commodity avg `-0.0164` n `13`; crypto_alt avg `-0.5531` n `240`; crypto_major avg `0.2399` n `8`; equity avg `0.7841` n `170`; fx avg `0.0645` n `6`; index avg `0.0763` n `27`; metal avg `-0.1173` n `21`; unknown avg `-0.2878` n `1231`
- 24h: commodity avg `-0.2523` n `13`; crypto_alt avg `0.2593` n `240`; crypto_major avg `-1.2226` n `8`; equity avg `1.1918` n `170`; fx avg `0.0583` n `6`; index avg `0.1873` n `27`; metal avg `-0.258` n `21`; unknown avg `279.8473` n `1112`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1296`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1277`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.122`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0942`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0936`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.081`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0805`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0794`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0792`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0759`, n `668`, weak_sample_signal
