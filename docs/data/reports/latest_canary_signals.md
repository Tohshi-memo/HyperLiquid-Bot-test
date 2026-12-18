# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T13:22:33.999174+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0126` n `13`; crypto_alt avg `-0.1816` n `240`; crypto_major avg `-0.335` n `8`; equity avg `-0.1717` n `170`; fx avg `0.0159` n `6`; index avg `-0.0076` n `27`; metal avg `0.0288` n `21`; unknown avg `0.068` n `1281`
- 1h: commodity avg `0.0209` n `13`; crypto_alt avg `-0.3712` n `240`; crypto_major avg `-0.7163` n `8`; equity avg `-0.5204` n `170`; fx avg `-0.0268` n `6`; index avg `-0.0355` n `27`; metal avg `0.0047` n `21`; unknown avg `0.1547` n `1261`
- 4h: commodity avg `0.1172` n `13`; crypto_alt avg `-0.238` n `240`; crypto_major avg `-0.2898` n `8`; equity avg `-0.0337` n `170`; fx avg `-0.0161` n `6`; index avg `-0.0103` n `27`; metal avg `0.0183` n `21`; unknown avg `-0.2287` n `1249`
- 24h: commodity avg `-0.3062` n `13`; crypto_alt avg `-0.1668` n `240`; crypto_major avg `-1.7245` n `8`; equity avg `0.8588` n `170`; fx avg `0.055` n `6`; index avg `0.1805` n `27`; metal avg `-0.4061` n `21`; unknown avg `279.6414` n `1114`

## Correlations

- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1372`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.127`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1225`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1017`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0936`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0892`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0814`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0778`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.077`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0733`, n `668`, weak_sample_signal
