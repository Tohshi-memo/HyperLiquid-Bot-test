# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T21:37:33.355543+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0234` n `13`; crypto_alt avg `0.0236` n `240`; crypto_major avg `0.152` n `8`; equity avg `-0.0915` n `170`; fx avg `0.0076` n `6`; index avg `-0.0048` n `27`; metal avg `0.0561` n `21`; unknown avg `1.1663` n `1283`
- 1h: commodity avg `-0.0028` n `13`; crypto_alt avg `-0.0453` n `240`; crypto_major avg `0.0076` n `8`; equity avg `0.2952` n `170`; fx avg `-0.0192` n `6`; index avg `-0.011` n `27`; metal avg `0.0375` n `21`; unknown avg `0.7131` n `1085`
- 4h: commodity avg `-0.0531` n `13`; crypto_alt avg `0.0109` n `240`; crypto_major avg `0.3641` n `8`; equity avg `0.5567` n `170`; fx avg `0.0009` n `6`; index avg `-0.0084` n `27`; metal avg `0.0742` n `21`; unknown avg `2.0385` n `1073`
- 24h: commodity avg `-0.0054` n `13`; crypto_alt avg `0.1366` n `240`; crypto_major avg `0.0751` n `8`; equity avg `1.8709` n `170`; fx avg `-0.0548` n `6`; index avg `0.1308` n `27`; metal avg `-0.1678` n `21`; unknown avg `-0.1112` n `967`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1211`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1117`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0856`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0833`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0817`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0785`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0762`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0741`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0739`, n `668`, weak_sample_signal
