# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T10:07:27.948670+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0047` n `13`; crypto_alt avg `-0.0454` n `240`; crypto_major avg `0.0897` n `8`; equity avg `-0.0326` n `168`; fx avg `0.014` n `6`; index avg `0.002` n `27`; metal avg `0.0461` n `21`; unknown avg `7.9277` n `1253`
- 1h: commodity avg `0.2396` n `13`; crypto_alt avg `-0.5525` n `240`; crypto_major avg `-0.4816` n `8`; equity avg `-0.2941` n `168`; fx avg `0.0356` n `6`; index avg `-0.0362` n `27`; metal avg `-0.009` n `21`; unknown avg `2.9644` n `1259`
- 4h: commodity avg `0.2109` n `13`; crypto_alt avg `-0.2353` n `240`; crypto_major avg `-0.4707` n `8`; equity avg `-0.2756` n `168`; fx avg `0.1061` n `6`; index avg `-0.0218` n `27`; metal avg `0.2047` n `21`; unknown avg `100.2144` n `1228`
- 24h: commodity avg `1.3397` n `13`; crypto_alt avg `-1.419` n `240`; crypto_major avg `-1.6494` n `8`; equity avg `-0.5699` n `168`; fx avg `0.0247` n `6`; index avg `-0.0318` n `27`; metal avg `-0.1143` n `21`; unknown avg `5.0518` n `1102`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1025`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0721`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0704`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0679`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0642`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0639`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0628`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0603`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0503`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0503`, n `668`, weak_sample_signal
