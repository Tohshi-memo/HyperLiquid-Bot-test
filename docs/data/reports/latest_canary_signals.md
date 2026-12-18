# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T11:37:34.278838+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0194` n `13`; crypto_alt avg `-0.0896` n `240`; crypto_major avg `-0.148` n `8`; equity avg `0.0536` n `170`; fx avg `-0.0104` n `6`; index avg `0.0089` n `27`; metal avg `0.0013` n `21`; unknown avg `-0.0081` n `1279`
- 1h: commodity avg `0.0343` n `13`; crypto_alt avg `-0.1283` n `240`; crypto_major avg `0.4285` n `8`; equity avg `-0.0039` n `170`; fx avg `-0.0437` n `6`; index avg `-0.0095` n `27`; metal avg `0.0283` n `21`; unknown avg `0.0473` n `1261`
- 4h: commodity avg `-0.121` n `13`; crypto_alt avg `-0.6167` n `240`; crypto_major avg `-0.1096` n `8`; equity avg `0.8199` n `170`; fx avg `0.0617` n `6`; index avg `0.072` n `27`; metal avg `-0.126` n `21`; unknown avg `-0.3092` n `1183`
- 24h: commodity avg `-0.366` n `13`; crypto_alt avg `0.3872` n `240`; crypto_major avg `-1.2263` n `8`; equity avg `1.2735` n `170`; fx avg `-0.0085` n `6`; index avg `0.1889` n `27`; metal avg `-0.1691` n `21`; unknown avg `280.0769` n `1112`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.127`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1148`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0957`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0955`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0946`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0831`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0817`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0812`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0784`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.078`, n `668`, weak_sample_signal
