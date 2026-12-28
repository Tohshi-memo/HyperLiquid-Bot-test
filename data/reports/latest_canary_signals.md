# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T15:37:54.839035+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.17` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.019` n `13`; crypto_alt avg `-0.0166` n `240`; crypto_major avg `0.1082` n `8`; equity avg `-0.089` n `206`; fx avg `0.0045` n `6`; index avg `-0.001` n `27`; metal avg `0.0458` n `21`; unknown avg `-0.052` n `1372`
- 1h: commodity avg `-0.2414` n `13`; crypto_alt avg `0.1764` n `240`; crypto_major avg `0.3704` n `8`; equity avg `0.3231` n `206`; fx avg `-0.0205` n `6`; index avg `0.0411` n `27`; metal avg `0.0699` n `21`; unknown avg `28.0804` n `1348`
- 4h: commodity avg `-0.667` n `13`; crypto_alt avg `0.1073` n `240`; crypto_major avg `0.276` n `8`; equity avg `0.5563` n `206`; fx avg `-0.0259` n `6`; index avg `0.0749` n `27`; metal avg `0.0193` n `21`; unknown avg `29.5851` n `1332`
- 24h: commodity avg `-0.9181` n `13`; crypto_alt avg `-3.281` n `240`; crypto_major avg `-2.5425` n `8`; equity avg `-1.5808` n `206`; fx avg `0.084` n `6`; index avg `-0.0866` n `27`; metal avg `-0.4259` n `21`; unknown avg `38.9792` n `993`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1594`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1201`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1162`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1092`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1088`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1011`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.091`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0899`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0875`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0839`, n `668`, weak_sample_signal
