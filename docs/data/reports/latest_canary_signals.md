# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T13:07:34.691721+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0981` n `13`; crypto_alt avg `-0.0243` n `239`; crypto_major avg `-0.1415` n `8`; equity avg `-0.1788` n `168`; fx avg `-0.0198` n `6`; index avg `-0.0088` n `27`; metal avg `0.016` n `21`; unknown avg `2.1424` n `1255`
- 1h: commodity avg `0.2096` n `13`; crypto_alt avg `0.0362` n `239`; crypto_major avg `0.0775` n `8`; equity avg `-0.2536` n `168`; fx avg `-0.0329` n `6`; index avg `-0.0172` n `27`; metal avg `0.0285` n `21`; unknown avg `1.4688` n `1259`
- 4h: commodity avg `0.3369` n `13`; crypto_alt avg `0.3064` n `239`; crypto_major avg `0.3196` n `8`; equity avg `1.184` n `168`; fx avg `-0.0089` n `6`; index avg `0.076` n `27`; metal avg `0.1437` n `21`; unknown avg `0.8488` n `1247`
- 24h: commodity avg `0.2322` n `13`; crypto_alt avg `2.9505` n `239`; crypto_major avg `3.079` n `8`; equity avg `3.1624` n `168`; fx avg `-0.013` n `6`; index avg `0.2186` n `27`; metal avg `0.2289` n `21`; unknown avg `53.054` n `1119`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0866`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0864`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0719`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.07`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0641`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0636`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0612`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0587`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0527`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0523`, n `668`, weak_sample_signal
