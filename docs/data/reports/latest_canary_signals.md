# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T13:07:40.664681+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.017` n `13`; crypto_alt avg `0.0425` n `240`; crypto_major avg `0.2334` n `8`; equity avg `0.093` n `169`; fx avg `-0.0115` n `6`; index avg `0.0241` n `27`; metal avg `0.0925` n `21`; unknown avg `0.3739` n `1256`
- 1h: commodity avg `0.1726` n `13`; crypto_alt avg `0.0848` n `240`; crypto_major avg `0.1994` n `8`; equity avg `0.1699` n `169`; fx avg `-0.0114` n `6`; index avg `0.0166` n `27`; metal avg `0.1154` n `21`; unknown avg `0.1177` n `1252`
- 4h: commodity avg `0.4603` n `13`; crypto_alt avg `0.1773` n `240`; crypto_major avg `1.1531` n `8`; equity avg `0.6849` n `169`; fx avg `-0.0008` n `6`; index avg `0.0585` n `27`; metal avg `0.3254` n `21`; unknown avg `0.5327` n `1242`
- 24h: commodity avg `0.0838` n `13`; crypto_alt avg `0.2878` n `240`; crypto_major avg `-1.1619` n `8`; equity avg `1.398` n `169`; fx avg `-0.0632` n `6`; index avg `0.0619` n `27`; metal avg `0.1524` n `21`; unknown avg `79.6163` n `1070`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1454`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1083`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0969`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0887`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0811`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0559`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0515`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0501`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0499`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0489`, n `668`, weak_sample_signal
