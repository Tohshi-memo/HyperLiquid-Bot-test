# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T16:52:33.983994+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0072` n `13`; crypto_alt avg `-0.2222` n `240`; crypto_major avg `-0.0739` n `8`; equity avg `0.0568` n `206`; fx avg `-0.0011` n `6`; index avg `-0.0002` n `27`; metal avg `-0.0219` n `21`; unknown avg `0.0857` n `1507`
- 1h: commodity avg `-0.1126` n `13`; crypto_alt avg `-0.48` n `240`; crypto_major avg `-0.3423` n `8`; equity avg `-0.3594` n `206`; fx avg `-0.0369` n `6`; index avg `-0.0386` n `27`; metal avg `-0.1919` n `21`; unknown avg `0.6292` n `1446`
- 4h: commodity avg `-0.2656` n `13`; crypto_alt avg `-0.5954` n `240`; crypto_major avg `-0.5264` n `8`; equity avg `-1.2467` n `206`; fx avg `0.0098` n `6`; index avg `-0.1694` n `27`; metal avg `0.0389` n `21`; unknown avg `5.2043` n `1446`
- 24h: commodity avg `-0.9836` n `13`; crypto_alt avg `1.559` n `240`; crypto_major avg `-0.1956` n `8`; equity avg `-1.2767` n `206`; fx avg `-0.0989` n `6`; index avg `-0.1233` n `27`; metal avg `-0.3959` n `21`; unknown avg `1.2109` n `1072`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1733`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1607`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.123`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1179`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1137`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1055`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0938`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.0891`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0849`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0835`, n `668`, weak_sample_signal
