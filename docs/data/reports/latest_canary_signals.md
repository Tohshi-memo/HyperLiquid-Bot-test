# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T16:52:32.053353+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0477` n `13`; crypto_alt avg `0.0125` n `240`; crypto_major avg `-0.0936` n `8`; equity avg `0.1501` n `188`; fx avg `0.0051` n `6`; index avg `0.0242` n `27`; metal avg `0.0117` n `21`; unknown avg `0.9667` n `1366`
- 1h: commodity avg `-0.1019` n `13`; crypto_alt avg `-0.5741` n `240`; crypto_major avg `-0.3864` n `8`; equity avg `-0.2043` n `188`; fx avg `-0.0138` n `6`; index avg `-0.0084` n `27`; metal avg `-0.1274` n `21`; unknown avg `149.6404` n `1334`
- 4h: commodity avg `0.1834` n `13`; crypto_alt avg `-0.2957` n `240`; crypto_major avg `-0.0164` n `8`; equity avg `-0.3617` n `188`; fx avg `-0.0124` n `6`; index avg `0.0337` n `27`; metal avg `0.1914` n `21`; unknown avg `-0.9005` n `1328`
- 24h: commodity avg `0.8055` n `13`; crypto_alt avg `-1.2164` n `240`; crypto_major avg `-0.8195` n `8`; equity avg `-2.4672` n `188`; fx avg `0.043` n `6`; index avg `-0.17` n `27`; metal avg `-0.2711` n `21`; unknown avg `0.0218` n `992`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.125`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1223`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1187`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0753`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0741`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.072`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0717`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0658`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0647`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0625`, n `668`, weak_sample_signal
