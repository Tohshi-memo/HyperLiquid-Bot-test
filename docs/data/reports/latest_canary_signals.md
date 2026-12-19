# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T09:52:37.747485+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0039` n `13`; crypto_alt avg `-0.0067` n `240`; crypto_major avg `0.0892` n `8`; equity avg `-0.038` n `170`; fx avg `-0.0083` n `6`; index avg `-0.0006` n `27`; metal avg `-0.005` n `21`; unknown avg `0.079` n `1276`
- 1h: commodity avg `-0.0126` n `13`; crypto_alt avg `0.0703` n `240`; crypto_major avg `-0.0209` n `8`; equity avg `-0.0607` n `170`; fx avg `-0.0091` n `6`; index avg `-0.0014` n `27`; metal avg `-0.0033` n `21`; unknown avg `7.8963` n `1220`
- 4h: commodity avg `-0.0032` n `13`; crypto_alt avg `0.3748` n `240`; crypto_major avg `0.1767` n `8`; equity avg `-0.0286` n `170`; fx avg `-0.0258` n `6`; index avg `0.0015` n `27`; metal avg `0.0066` n `21`; unknown avg `8.202` n `1166`
- 24h: commodity avg `0.167` n `13`; crypto_alt avg `4.8247` n `240`; crypto_major avg `6.2763` n `8`; equity avg `3.0772` n `170`; fx avg `-0.0885` n `6`; index avg `0.2186` n `27`; metal avg `0.3034` n `21`; unknown avg `13.3317` n `973`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1173`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0878`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0819`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0801`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0787`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0754`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0747`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0729`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0698`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0658`, n `668`, weak_sample_signal
