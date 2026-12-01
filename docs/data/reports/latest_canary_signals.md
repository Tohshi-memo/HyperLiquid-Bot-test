# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T18:52:31.668205+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0339` n `13`; crypto_alt avg `0.2892` n `240`; crypto_major avg `0.3126` n `8`; equity avg `0.165` n `168`; fx avg `0.0066` n `6`; index avg `0.0156` n `27`; metal avg `0.0636` n `21`; unknown avg `1.2525` n `1258`
- 1h: commodity avg `0.0139` n `13`; crypto_alt avg `0.366` n `240`; crypto_major avg `0.3814` n `8`; equity avg `-0.0473` n `168`; fx avg `0.0274` n `6`; index avg `-0.0033` n `27`; metal avg `0.0587` n `21`; unknown avg `4.4425` n `1244`
- 4h: commodity avg `-0.0708` n `13`; crypto_alt avg `0.3716` n `240`; crypto_major avg `-0.0994` n `8`; equity avg `0.8415` n `168`; fx avg `0.0169` n `6`; index avg `0.0647` n `27`; metal avg `-0.1999` n `21`; unknown avg `2.0912` n `1210`
- 24h: commodity avg `1.1507` n `13`; crypto_alt avg `3.4722` n `240`; crypto_major avg `3.488` n `8`; equity avg `2.9072` n `168`; fx avg `0.1007` n `6`; index avg `0.2079` n `27`; metal avg `0.0534` n `21`; unknown avg `47.021` n `1084`

## Correlations

- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0804`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.073`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.073`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0714`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0704`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0657`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0602`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0582`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0536`, n `668`, weak_sample_signal
