# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T04:37:38.296409+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0064` n `13`; crypto_alt avg `0.1079` n `240`; crypto_major avg `0.0909` n `8`; equity avg `0.0876` n `170`; fx avg `-0.009` n `6`; index avg `0.0084` n `27`; metal avg `0.0024` n `21`; unknown avg `4.4419` n `1274`
- 1h: commodity avg `-0.002` n `13`; crypto_alt avg `0.2908` n `240`; crypto_major avg `0.1226` n `8`; equity avg `0.2471` n `170`; fx avg `-0.0032` n `6`; index avg `0.0023` n `27`; metal avg `0.0556` n `21`; unknown avg `3.6834` n `1242`
- 4h: commodity avg `0.3428` n `13`; crypto_alt avg `1.8769` n `240`; crypto_major avg `1.5376` n `8`; equity avg `0.8956` n `170`; fx avg `-0.013` n `6`; index avg `0.0398` n `27`; metal avg `0.2309` n `21`; unknown avg `1.2735` n `1230`
- 24h: commodity avg `1.0373` n `13`; crypto_alt avg `1.0432` n `240`; crypto_major avg `0.454` n `8`; equity avg `3.1137` n `170`; fx avg `-0.1223` n `6`; index avg `0.2283` n `27`; metal avg `0.137` n `21`; unknown avg `1.6391` n `1083`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1739`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1009`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0797`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0699`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0662`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0637`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0457`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0412`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0321`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `0.0306`, n `668`, weak_sample_signal
