# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T11:22:35.146205+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0243` n `13`; crypto_alt avg `0.0885` n `240`; crypto_major avg `0.4853` n `8`; equity avg `0.2266` n `169`; fx avg `0.0046` n `6`; index avg `0.02` n `27`; metal avg `0.0515` n `21`; unknown avg `1.3028` n `1265`
- 1h: commodity avg `0.0358` n `13`; crypto_alt avg `-0.2547` n `240`; crypto_major avg `0.0101` n `8`; equity avg `0.0387` n `169`; fx avg `0.0016` n `6`; index avg `0.0171` n `27`; metal avg `0.0729` n `21`; unknown avg `0.0821` n `1251`
- 4h: commodity avg `-0.2345` n `13`; crypto_alt avg `-0.371` n `240`; crypto_major avg `-0.5395` n `8`; equity avg `0.8428` n `169`; fx avg `-0.0268` n `6`; index avg `0.0851` n `27`; metal avg `0.2377` n `21`; unknown avg `5.0143` n `1165`
- 24h: commodity avg `-0.5534` n `13`; crypto_alt avg `0.513` n `240`; crypto_major avg `0.3941` n `8`; equity avg `-0.5348` n `169`; fx avg `-0.0589` n `6`; index avg `-0.1325` n `27`; metal avg `-0.8773` n `21`; unknown avg `159.3771` n `1096`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1008`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0889`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0825`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0802`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0779`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0761`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0685`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0678`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0614`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0598`, n `668`, weak_sample_signal
