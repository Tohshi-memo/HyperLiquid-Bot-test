# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T22:37:27.412374+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0106` n `13`; crypto_alt avg `-0.1021` n `240`; crypto_major avg `-0.2441` n `8`; equity avg `-0.0109` n `168`; fx avg `0.003` n `6`; index avg `-0.0019` n `27`; metal avg `0.0009` n `21`; unknown avg `40.0866` n `1243`
- 1h: commodity avg `0.0018` n `13`; crypto_alt avg `0.243` n `240`; crypto_major avg `-0.0582` n `8`; equity avg `-0.0633` n `168`; fx avg `0.0101` n `6`; index avg `-0.015` n `27`; metal avg `0.0118` n `21`; unknown avg `23.6161` n `1225`
- 4h: commodity avg `0.135` n `13`; crypto_alt avg `0.1076` n `240`; crypto_major avg `-0.2164` n `8`; equity avg `-0.2447` n `168`; fx avg `-0.0021` n `6`; index avg `-0.0326` n `27`; metal avg `0.0006` n `21`; unknown avg `203.7344` n `1127`
- 24h: commodity avg `0.2033` n `13`; crypto_alt avg `-0.0867` n `240`; crypto_major avg `-0.8894` n `8`; equity avg `0.4182` n `168`; fx avg `-0.0636` n `6`; index avg `-0.0018` n `27`; metal avg `0.8194` n `21`; unknown avg `166.7946` n `1030`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0773`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.077`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.076`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0632`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0599`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0568`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0555`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0533`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0498`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0463`, n `668`, weak_sample_signal
