# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T13:22:34.898747+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0304` n `13`; crypto_alt avg `-0.0367` n `240`; crypto_major avg `-0.1035` n `8`; equity avg `0.0048` n `206`; fx avg `-0.0006` n `6`; index avg `-0.0023` n `27`; metal avg `0.0577` n `21`; unknown avg `0.3714` n `1412`
- 1h: commodity avg `-0.0968` n `13`; crypto_alt avg `0.3289` n `240`; crypto_major avg `0.014` n `8`; equity avg `0.302` n `206`; fx avg `-0.0253` n `6`; index avg `0.0245` n `27`; metal avg `-0.0646` n `21`; unknown avg `0.2152` n `1386`
- 4h: commodity avg `-0.3022` n `13`; crypto_alt avg `-0.1185` n `240`; crypto_major avg `-0.9121` n `8`; equity avg `-0.1501` n `206`; fx avg `-0.0139` n `6`; index avg `-0.0094` n `27`; metal avg `-0.2976` n `21`; unknown avg `1.9814` n `1365`
- 24h: commodity avg `-0.579` n `13`; crypto_alt avg `1.1272` n `240`; crypto_major avg `-0.6205` n `8`; equity avg `1.3396` n `206`; fx avg `-0.128` n `6`; index avg `0.12` n `27`; metal avg `0.3772` n `21`; unknown avg `13.5793` n `1106`

## Correlations

- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1316`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1294`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1124`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1037`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0928`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0899`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0837`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0811`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0809`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0773`, n `668`, weak_sample_signal
