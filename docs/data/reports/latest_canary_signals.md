# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T18:22:28.607435+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0349` n `13`; crypto_alt avg `-0.2112` n `240`; crypto_major avg `-0.28` n `8`; equity avg `-0.0189` n `212`; fx avg `0.0036` n `6`; index avg `-0.0015` n `27`; metal avg `-0.0042` n `21`; unknown avg `1.0011` n `1507`
- 1h: commodity avg `0.1407` n `13`; crypto_alt avg `-0.5758` n `240`; crypto_major avg `-0.5569` n `8`; equity avg `-0.0447` n `212`; fx avg `0.0005` n `6`; index avg `0.0007` n `27`; metal avg `-0.0121` n `21`; unknown avg `5.3938` n `1475`
- 4h: commodity avg `0.1818` n `13`; crypto_alt avg `-0.1249` n `240`; crypto_major avg `-0.2341` n `8`; equity avg `-0.0547` n `212`; fx avg `0.0083` n `6`; index avg `-0.026` n `27`; metal avg `0.0118` n `21`; unknown avg `7.0573` n `1455`
- 24h: commodity avg `0.0596` n `13`; crypto_alt avg `2.0603` n `240`; crypto_major avg `1.3386` n `8`; equity avg `0.6922` n `212`; fx avg `0.0393` n `6`; index avg `0.0634` n `27`; metal avg `-0.1731` n `21`; unknown avg `0.3315` n `1060`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1511`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1429`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1418`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1411`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1285`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1257`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1221`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1173`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0968`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0925`, n `668`, weak_sample_signal
