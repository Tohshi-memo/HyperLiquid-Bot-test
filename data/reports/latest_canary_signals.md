# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T01:52:28.132839+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0101` n `13`; crypto_alt avg `0.1772` n `240`; crypto_major avg `0.2074` n `8`; equity avg `-0.022` n `198`; fx avg `-0.0044` n `6`; index avg `-0.0005` n `27`; metal avg `0.0001` n `21`; unknown avg `0.2588` n `1364`
- 1h: commodity avg `-0.0266` n `13`; crypto_alt avg `0.1026` n `240`; crypto_major avg `0.2704` n `8`; equity avg `0.0416` n `198`; fx avg `0.0016` n `6`; index avg `0.0065` n `27`; metal avg `-0.0059` n `21`; unknown avg `1.524` n `1350`
- 4h: commodity avg `-0.0253` n `13`; crypto_alt avg `0.7674` n `240`; crypto_major avg `1.3561` n `8`; equity avg `0.2567` n `198`; fx avg `-0.0139` n `6`; index avg `0.01` n `27`; metal avg `0.0091` n `21`; unknown avg `5.1989` n `1324`
- 24h: commodity avg `-0.5359` n `13`; crypto_alt avg `2.2233` n `240`; crypto_major avg `2.9463` n `8`; equity avg `0.7635` n `197`; fx avg `0.0475` n `6`; index avg `0.0029` n `27`; metal avg `0.2676` n `21`; unknown avg `0.7589` n `1091`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1335`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.127`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1113`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1038`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0855`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0801`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.074`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0728`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0617`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0566`, n `668`, weak_sample_signal
