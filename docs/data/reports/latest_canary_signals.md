# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T19:52:31.302343+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0093` n `13`; crypto_alt avg `-0.0651` n `239`; crypto_major avg `0.0592` n `8`; equity avg `0.1289` n `168`; fx avg `-0.0007` n `6`; index avg `0.0055` n `27`; metal avg `0.0242` n `21`; unknown avg `2.7121` n `1267`
- 1h: commodity avg `-0.1311` n `13`; crypto_alt avg `-0.5707` n `239`; crypto_major avg `-0.456` n `8`; equity avg `0.015` n `168`; fx avg `0.0055` n `6`; index avg `-0.0069` n `27`; metal avg `-0.0025` n `21`; unknown avg `-0.3572` n `1261`
- 4h: commodity avg `-0.5761` n `13`; crypto_alt avg `0.0079` n `239`; crypto_major avg `-0.5056` n `8`; equity avg `0.7529` n `168`; fx avg `-0.0081` n `6`; index avg `0.064` n `27`; metal avg `-0.041` n `21`; unknown avg `16.9862` n `1251`
- 24h: commodity avg `-0.5186` n `13`; crypto_alt avg `-1.4833` n `239`; crypto_major avg `-2.0732` n `8`; equity avg `1.7822` n `168`; fx avg `-0.2542` n `6`; index avg `0.2379` n `27`; metal avg `-0.4497` n `21`; unknown avg `395.6421` n `1029`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1055`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0962`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0816`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0811`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.08`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0781`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.075`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0681`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0654`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0476`, n `668`, weak_sample_signal
