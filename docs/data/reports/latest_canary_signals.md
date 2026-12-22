# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T01:37:31.621257+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0923` n `13`; crypto_alt avg `-0.1653` n `240`; crypto_major avg `-0.2269` n `8`; equity avg `0.2066` n `188`; fx avg `-0.0006` n `6`; index avg `0.0206` n `27`; metal avg `0.0737` n `21`; unknown avg `1.6247` n `1296`
- 1h: commodity avg `-0.1308` n `13`; crypto_alt avg `-0.2946` n `240`; crypto_major avg `-0.5251` n `8`; equity avg `0.1064` n `188`; fx avg `-0.0324` n `6`; index avg `-0.0039` n `27`; metal avg `-0.0497` n `21`; unknown avg `1.2663` n `1278`
- 4h: commodity avg `-0.1177` n `13`; crypto_alt avg `-0.4739` n `240`; crypto_major avg `0.0079` n `8`; equity avg `-0.005` n `188`; fx avg `-0.0016` n `6`; index avg `-0.0241` n `27`; metal avg `0.0068` n `21`; unknown avg `255.5545` n `1240`
- 24h: commodity avg `0.2172` n `13`; crypto_alt avg `-2.518` n `240`; crypto_major avg `-2.1303` n `8`; equity avg `0.6276` n `187`; fx avg `-0.0722` n `6`; index avg `0.069` n `27`; metal avg `-0.5288` n `21`; unknown avg `0.3557` n `818`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1245`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0926`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.091`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0815`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0784`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0773`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.075`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0665`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0658`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0629`, n `668`, weak_sample_signal
