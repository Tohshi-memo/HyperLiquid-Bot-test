# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T21:07:30.598807+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0135` n `13`; crypto_alt avg `0.3832` n `239`; crypto_major avg `0.499` n `8`; equity avg `-0.2294` n `168`; fx avg `0.0021` n `6`; index avg `-0.0658` n `27`; metal avg `-0.0638` n `21`; unknown avg `166.4123` n `1211`
- 1h: commodity avg `0.0543` n `13`; crypto_alt avg `0.8427` n `239`; crypto_major avg `1.0388` n `8`; equity avg `0.1184` n `168`; fx avg `-0.0139` n `6`; index avg `-0.0211` n `27`; metal avg `-0.0163` n `21`; unknown avg `166.745` n `1219`
- 4h: commodity avg `-0.2815` n `13`; crypto_alt avg `0.2819` n `239`; crypto_major avg `0.2343` n `8`; equity avg `0.1068` n `168`; fx avg `0.0017` n `6`; index avg `0.0034` n `27`; metal avg `-0.0705` n `21`; unknown avg `165.633` n `1213`
- 24h: commodity avg `-0.4086` n `13`; crypto_alt avg `0.0195` n `239`; crypto_major avg `-0.3598` n `8`; equity avg `2.1663` n `168`; fx avg `-0.2669` n `6`; index avg `0.2352` n `27`; metal avg `-0.4581` n `21`; unknown avg `354.4112` n `1019`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1088`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0877`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.082`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0804`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0759`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0736`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0664`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0641`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0556`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0496`, n `668`, weak_sample_signal
