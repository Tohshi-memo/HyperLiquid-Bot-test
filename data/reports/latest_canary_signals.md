# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T22:22:36.549134+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0057` n `13`; crypto_alt avg `0.0713` n `240`; crypto_major avg `-0.0382` n `8`; equity avg `-0.0294` n `168`; fx avg `-0.0015` n `6`; index avg `-0.0074` n `27`; metal avg `-0.0081` n `21`; unknown avg `39.3062` n `1264`
- 1h: commodity avg `0.0013` n `13`; crypto_alt avg `-0.2579` n `240`; crypto_major avg `-0.2492` n `8`; equity avg `-0.2751` n `168`; fx avg `0.0201` n `6`; index avg `-0.0255` n `27`; metal avg `-0.0003` n `21`; unknown avg `19.4338` n `1252`
- 4h: commodity avg `0.0084` n `13`; crypto_alt avg `-0.302` n `240`; crypto_major avg `-0.0355` n `8`; equity avg `-0.4212` n `168`; fx avg `0.0171` n `6`; index avg `0.0034` n `27`; metal avg `0.0178` n `21`; unknown avg `172.1498` n `1204`
- 24h: commodity avg `1.3167` n `13`; crypto_alt avg `1.5456` n `240`; crypto_major avg `1.4473` n `8`; equity avg `2.1502` n `168`; fx avg `0.097` n `6`; index avg `0.239` n `27`; metal avg `0.053` n `21`; unknown avg `5.3293` n `1096`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0847`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0776`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0729`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0694`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0673`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0628`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0549`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0538`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0501`, n `668`, weak_sample_signal
