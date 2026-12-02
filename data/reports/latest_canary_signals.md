# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T19:07:28.998297+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.041` n `13`; crypto_alt avg `0.1279` n `240`; crypto_major avg `0.2686` n `8`; equity avg `0.166` n `168`; fx avg `-0.0081` n `6`; index avg `0.0077` n `27`; metal avg `0.0115` n `21`; unknown avg `2.7733` n `1253`
- 1h: commodity avg `0.1954` n `13`; crypto_alt avg `-0.1919` n `240`; crypto_major avg `0.1382` n `8`; equity avg `0.25` n `168`; fx avg `-0.0102` n `6`; index avg `0.0004` n `27`; metal avg `-0.0214` n `21`; unknown avg `81.2414` n `1231`
- 4h: commodity avg `-0.0586` n `13`; crypto_alt avg `-0.4792` n `240`; crypto_major avg `0.1107` n `8`; equity avg `0.4144` n `168`; fx avg `-0.0682` n `6`; index avg `0.0351` n `27`; metal avg `-0.0362` n `21`; unknown avg `85.1128` n `1213`
- 24h: commodity avg `0.2659` n `13`; crypto_alt avg `-1.4471` n `240`; crypto_major avg `-1.566` n `8`; equity avg `-0.1438` n `168`; fx avg `-0.0835` n `6`; index avg `0.0095` n `27`; metal avg `0.7512` n `21`; unknown avg `5.3984` n `1092`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0789`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0781`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0741`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0646`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0597`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.058`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0572`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0524`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0506`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0502`, n `668`, weak_sample_signal
