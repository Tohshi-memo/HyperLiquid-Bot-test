# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T23:07:27.904223+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.62` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0548` n `13`; crypto_alt avg `0.0148` n `240`; crypto_major avg `-0.1342` n `8`; equity avg `-0.1465` n `169`; fx avg `0.0059` n `6`; index avg `-0.015` n `27`; metal avg `-0.0588` n `21`; unknown avg `-0.3001` n `1208`
- 1h: commodity avg `-0.0575` n `13`; crypto_alt avg `0.1637` n `240`; crypto_major avg `0.0352` n `8`; equity avg `-0.1768` n `169`; fx avg `-0.0113` n `6`; index avg `-0.0147` n `27`; metal avg `-0.0594` n `21`; unknown avg `-0.3333` n `1208`
- 4h: commodity avg `-0.0236` n `13`; crypto_alt avg `-0.491` n `240`; crypto_major avg `-0.4952` n `8`; equity avg `-0.2838` n `169`; fx avg `-0.0052` n `6`; index avg `-0.0261` n `27`; metal avg `-0.0891` n `21`; unknown avg `-0.1505` n `1143`
- 24h: commodity avg `0.2627` n `13`; crypto_alt avg `0.6969` n `240`; crypto_major avg `-0.0786` n `8`; equity avg `0.2854` n `169`; fx avg `0.1281` n `6`; index avg `0.1191` n `27`; metal avg `-0.3182` n `21`; unknown avg `44.5467` n `1082`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1424`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1259`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1074`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1023`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0893`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0887`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0885`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0845`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0832`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0816`, n `668`, weak_sample_signal
