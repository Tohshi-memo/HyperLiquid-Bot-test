# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T22:37:37.087927+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0043` n `13`; crypto_alt avg `-0.2596` n `240`; crypto_major avg `-0.1899` n `8`; equity avg `0.0004` n `170`; fx avg `0.0016` n `6`; index avg `-0.0005` n `27`; metal avg `-0.0059` n `21`; unknown avg `-0.0745` n `1265`
- 1h: commodity avg `-0.0148` n `13`; crypto_alt avg `0.3492` n `240`; crypto_major avg `0.4641` n `8`; equity avg `-0.0025` n `170`; fx avg `0.0473` n `6`; index avg `-0.0157` n `27`; metal avg `-0.0002` n `21`; unknown avg `11.8085` n `1243`
- 4h: commodity avg `-0.1049` n `13`; crypto_alt avg `0.046` n `240`; crypto_major avg `0.371` n `8`; equity avg `0.4519` n `170`; fx avg `0.0454` n `6`; index avg `-0.0227` n `27`; metal avg `-0.0048` n `21`; unknown avg `18.1988` n `1065`
- 24h: commodity avg `-0.0855` n `13`; crypto_alt avg `0.8349` n `240`; crypto_major avg `1.1081` n `8`; equity avg `2.2683` n `170`; fx avg `-0.0158` n `6`; index avg `0.1197` n `27`; metal avg `-0.1493` n `21`; unknown avg `17.2693` n `965`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1198`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0915`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0839`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0827`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0814`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0814`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0763`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0754`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0728`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0708`, n `668`, weak_sample_signal
