# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T07:52:26.963802+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0312` n `13`; crypto_alt avg `0.0707` n `239`; crypto_major avg `0.122` n `8`; equity avg `0.0284` n `168`; fx avg `-0.0113` n `6`; index avg `0.001` n `27`; metal avg `-0.0261` n `21`; unknown avg `0.1759` n `1265`
- 1h: commodity avg `-0.0976` n `13`; crypto_alt avg `-0.2058` n `239`; crypto_major avg `-0.3482` n `8`; equity avg `-0.2137` n `168`; fx avg `-0.0145` n `6`; index avg `0.0006` n `27`; metal avg `-0.0627` n `21`; unknown avg `40.0709` n `1253`
- 4h: commodity avg `-0.051` n `13`; crypto_alt avg `-0.0099` n `239`; crypto_major avg `-0.6705` n `8`; equity avg `0.5543` n `168`; fx avg `-0.0391` n `6`; index avg `0.1162` n `27`; metal avg `-0.0836` n `21`; unknown avg `7.581` n `1233`
- 24h: commodity avg `0.1167` n `13`; crypto_alt avg `1.2313` n `239`; crypto_major avg `1.6167` n `8`; equity avg `2.2154` n `168`; fx avg `-0.1141` n `6`; index avg `0.3368` n `27`; metal avg `0.0167` n `20`; unknown avg `237.2714` n `966`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1455`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.135`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1189`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.117`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0804`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0749`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0706`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0693`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0668`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0665`, n `668`, weak_sample_signal
