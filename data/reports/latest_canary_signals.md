# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T16:22:33.088058+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0044` n `13`; crypto_alt avg `-0.2035` n `240`; crypto_major avg `-0.3217` n `8`; equity avg `-0.3273` n `168`; fx avg `-0.0141` n `6`; index avg `-0.0223` n `27`; metal avg `0.0085` n `21`; unknown avg `201.3282` n `1244`
- 1h: commodity avg `0.0373` n `13`; crypto_alt avg `0.8763` n `240`; crypto_major avg `0.258` n `8`; equity avg `0.9337` n `168`; fx avg `0.0214` n `6`; index avg `0.1132` n `27`; metal avg `-0.0087` n `21`; unknown avg `3.3202` n `1230`
- 4h: commodity avg `0.8535` n `13`; crypto_alt avg `0.2173` n `240`; crypto_major avg `-0.6875` n `8`; equity avg `0.3956` n `168`; fx avg `-0.0788` n `6`; index avg `0.0258` n `27`; metal avg `-0.4735` n `21`; unknown avg `1.0919` n `1230`
- 24h: commodity avg `1.002` n `13`; crypto_alt avg `3.5752` n `240`; crypto_major avg `2.8678` n `8`; equity avg `2.6829` n `168`; fx avg `0.0553` n `6`; index avg `0.2186` n `27`; metal avg `-0.0289` n `21`; unknown avg `45.8396` n `1098`

## Correlations

- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0862`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0747`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.07`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0696`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0686`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0684`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0671`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.061`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0583`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `0.0509`, n `668`, weak_sample_signal
