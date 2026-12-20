# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T16:22:30.100845+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.014` n `13`; crypto_alt avg `0.1348` n `240`; crypto_major avg `0.151` n `8`; equity avg `0.0636` n `170`; fx avg `0.0014` n `6`; index avg `0.008` n `27`; metal avg `0.0044` n `21`; unknown avg `0.3145` n `1287`
- 1h: commodity avg `-0.0099` n `13`; crypto_alt avg `-0.0901` n `240`; crypto_major avg `0.2079` n `8`; equity avg `0.1328` n `170`; fx avg `0.0043` n `6`; index avg `0.0168` n `27`; metal avg `0.0073` n `21`; unknown avg `0.2039` n `1257`
- 4h: commodity avg `-0.0014` n `13`; crypto_alt avg `-0.3255` n `240`; crypto_major avg `-0.5095` n `8`; equity avg `-0.0245` n `170`; fx avg `0.018` n `6`; index avg `0.0063` n `27`; metal avg `0.0029` n `21`; unknown avg `1.0853` n `1255`
- 24h: commodity avg `0.0288` n `13`; crypto_alt avg `-1.6948` n `240`; crypto_major avg `-1.119` n `8`; equity avg `-0.5589` n `170`; fx avg `0.0` n `6`; index avg `-0.0312` n `27`; metal avg `-0.0339` n `21`; unknown avg `0.7255` n `1002`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1148`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0923`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0877`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.081`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0764`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0749`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0663`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0662`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.066`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0614`, n `668`, weak_sample_signal
