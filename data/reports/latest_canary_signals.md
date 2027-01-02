# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T07:22:37.553347+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.99` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0415` n `13`; crypto_alt avg `0.1207` n `240`; crypto_major avg `0.0363` n `8`; equity avg `-0.0548` n `212`; fx avg `-0.0037` n `6`; index avg `-0.0139` n `27`; metal avg `0.0011` n `21`; unknown avg `-0.1534` n `1505`
- 1h: commodity avg `-0.0391` n `13`; crypto_alt avg `-0.202` n `240`; crypto_major avg `-0.0452` n `8`; equity avg `-0.2964` n `212`; fx avg `-0.0061` n `6`; index avg `-0.0413` n `27`; metal avg `-0.0201` n `21`; unknown avg `2.1545` n `1477`
- 4h: commodity avg `0.5672` n `13`; crypto_alt avg `-0.3683` n `240`; crypto_major avg `-0.4055` n `8`; equity avg `-0.853` n `212`; fx avg `0.0061` n `6`; index avg `-0.1011` n `27`; metal avg `0.0163` n `21`; unknown avg `1.9854` n `1427`
- 24h: commodity avg `1.6653` n `13`; crypto_alt avg `-4.2142` n `240`; crypto_major avg `-3.5587` n `8`; equity avg `-2.0777` n `212`; fx avg `-0.0193` n `6`; index avg `-0.2945` n `27`; metal avg `-0.1984` n `21`; unknown avg `1.9085` n `1109`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2338`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1515`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1453`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1398`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1307`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1289`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1251`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1201`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1194`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1166`, n `668`, weak_sample_signal
