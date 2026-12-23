# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T00:37:58.598007+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.77` - Polymarket crypto volume is unusually high.
- 1h_crypto_equity_divergence: score `-1.7017` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_index_leads_crypto: score `1.5217` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0181` n `13`; crypto_alt avg `-0.3181` n `240`; crypto_major avg `-0.5493` n `8`; equity avg `0.1798` n `188`; fx avg `0.0034` n `6`; index avg `0.0374` n `27`; metal avg `0.0073` n `21`; unknown avg `1.0962` n `1368`
- 1h: commodity avg `-0.0683` n `13`; crypto_alt avg `-0.852` n `240`; crypto_major avg `-1.3919` n `8`; equity avg `0.3098` n `188`; fx avg `0.011` n `6`; index avg `0.1298` n `27`; metal avg `0.0115` n `21`; unknown avg `6.4242` n `1340`
- 4h: commodity avg `-0.121` n `13`; crypto_alt avg `1.1562` n `240`; crypto_major avg `1.327` n `8`; equity avg `1.0268` n `188`; fx avg `0.0066` n `6`; index avg `0.1627` n `27`; metal avg `0.1185` n `21`; unknown avg `11.6013` n `1186`
- 24h: commodity avg `0.5897` n `13`; crypto_alt avg `1.9758` n `240`; crypto_major avg `3.2027` n `8`; equity avg `-1.6649` n `188`; fx avg `0.051` n `6`; index avg `-0.0487` n `27`; metal avg `-0.1694` n `21`; unknown avg `4.9956` n `1020`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1743`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1375`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0901`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0874`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0858`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0767`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0728`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0634`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.055`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.055`, n `668`, weak_sample_signal
