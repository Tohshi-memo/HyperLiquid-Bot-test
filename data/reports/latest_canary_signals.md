# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T11:52:38.933638+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0042` n `13`; crypto_alt avg `-0.1131` n `240`; crypto_major avg `-0.2367` n `8`; equity avg `0.0369` n `188`; fx avg `0.0084` n `6`; index avg `0.0031` n `27`; metal avg `-0.0222` n `21`; unknown avg `0.1789` n `1358`
- 1h: commodity avg `0.091` n `13`; crypto_alt avg `-0.0948` n `240`; crypto_major avg `-0.3494` n `8`; equity avg `-0.0989` n `188`; fx avg `0.004` n `6`; index avg `-0.013` n `27`; metal avg `0.0076` n `21`; unknown avg `-0.2282` n `1242`
- 4h: commodity avg `0.2828` n `13`; crypto_alt avg `0.9854` n `240`; crypto_major avg `1.2596` n `8`; equity avg `-0.1904` n `188`; fx avg `0.0612` n `6`; index avg `-0.0572` n `27`; metal avg `-0.0578` n `21`; unknown avg `-0.0666` n `1192`
- 24h: commodity avg `0.7952` n `13`; crypto_alt avg `-0.9592` n `240`; crypto_major avg `-0.5529` n `8`; equity avg `-3.0199` n `187`; fx avg `0.0866` n `6`; index avg `-0.3385` n `27`; metal avg `-0.5227` n `21`; unknown avg `0.0335` n `996`

## Correlations

- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1229`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1139`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1136`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0827`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0808`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0806`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0754`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0697`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0648`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0637`, n `668`, weak_sample_signal
