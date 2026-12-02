# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T12:07:29.127735+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0593` n `13`; crypto_alt avg `0.0586` n `240`; crypto_major avg `-0.0617` n `8`; equity avg `-0.0762` n `168`; fx avg `-0.0121` n `6`; index avg `-0.0051` n `27`; metal avg `0.0157` n `21`; unknown avg `0.0662` n `1247`
- 1h: commodity avg `0.0617` n `13`; crypto_alt avg `0.3673` n `240`; crypto_major avg `0.4031` n `8`; equity avg `0.4232` n `168`; fx avg `0.0181` n `6`; index avg `0.0424` n `27`; metal avg `0.0893` n `21`; unknown avg `45.7988` n `1251`
- 4h: commodity avg `0.184` n `13`; crypto_alt avg `-0.1168` n `240`; crypto_major avg `-0.7939` n `8`; equity avg `-0.1127` n `168`; fx avg `0.0801` n `6`; index avg `-0.0111` n `27`; metal avg `0.1487` n `21`; unknown avg `97.1694` n `1201`
- 24h: commodity avg `1.2133` n `13`; crypto_alt avg `-0.9097` n `240`; crypto_major avg `-1.5514` n `8`; equity avg `-1.0132` n `168`; fx avg `0.0332` n `6`; index avg `-0.0366` n `27`; metal avg `-0.0898` n `21`; unknown avg `5.2976` n `1096`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1064`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0845`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0726`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0718`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0701`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0681`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0665`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0648`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0603`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0518`, n `668`, weak_sample_signal
