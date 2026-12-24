# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T06:22:34.676152+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0277` n `13`; crypto_alt avg `0.155` n `240`; crypto_major avg `0.2742` n `8`; equity avg `0.0665` n `196`; fx avg `0.003` n `6`; index avg `0.002` n `27`; metal avg `0.1402` n `21`; unknown avg `1.131` n `1366`
- 1h: commodity avg `-0.116` n `13`; crypto_alt avg `0.6772` n `240`; crypto_major avg `0.7006` n `8`; equity avg `0.0696` n `196`; fx avg `0.0086` n `6`; index avg `0.0027` n `27`; metal avg `0.2098` n `21`; unknown avg `3.4542` n `1320`
- 4h: commodity avg `-0.1826` n `13`; crypto_alt avg `0.4468` n `240`; crypto_major avg `0.9852` n `8`; equity avg `0.2674` n `196`; fx avg `0.0015` n `6`; index avg `0.0176` n `27`; metal avg `0.3886` n `21`; unknown avg `3.0653` n `1297`
- 24h: commodity avg `-0.8058` n `13`; crypto_alt avg `1.8041` n `240`; crypto_major avg `2.0475` n `8`; equity avg `2.2515` n `196`; fx avg `-0.0015` n `6`; index avg `0.1974` n `27`; metal avg `1.0464` n `21`; unknown avg `6.2539` n `1076`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1273`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1203`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1082`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1029`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0958`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0955`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0955`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0877`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0802`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.075`, n `668`, weak_sample_signal
